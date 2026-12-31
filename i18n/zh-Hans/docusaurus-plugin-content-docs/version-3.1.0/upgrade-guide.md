---
title: 从 Ambari 3.0.0 升级到 3.1.0
---

<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements. See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License. You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# 将 Ambari Server 和 Agent 从 3.0.0 升级到 3.1.0 {#plan-the-310-upgrade}

本文只升级 Ambari，不升级 Hadoop 技术栈。示例使用 Rocky Linux 8 的 RPM 包和独立的 PostgreSQL 数据库。保留原有技术栈版本、服务账号和数据目录。停止 Ambari 不会停止运行中的业务服务，但升级期间不能通过 Ambari 管理它们。

更换 RPM 前，先确认能[恢复到 3.0.0](#rollback)。仅降级软件包无法撤销数据库迁移。

## 维护前的准备 {#before-the-maintenance-window}

保留当前使用的 3.0.0 RPM 和依赖包。从[同一次 3.1.0 构建](./release-baseline.md)中取得配套的 Server 和 Agent 包，核对签名、版本和架构。逐台检查 [Python 运行环境](./platform/python-runtime.md)和 [RPM 依赖](./platform/rpm-packaging.md)。在 Rocky 8 上，`python3` 不一定是 Agent 需要的解释器。

检查**现有技术栈**的软件仓库是否仍可用。例如，BIGTOP 3.3.0 安装 HDFS 时，即使没有启用 Ranger 授权，也可能需要 `ranger_3_3_0-hdfs-plugin`。应在停机前补齐依赖，不要为此开启 Ranger。

记录一次成功的服务检查，并准备可以重复验证的业务操作，例如核对已有 HDFS 文件的 ID 和校验值、提交一个小型 YARN 作业。如果使用 Ambari Metrics System（AMS），先阅读[监控迁移指南](./monitoring/migration.md)。数据库升级不会导入历史指标或转换旧组件。新监控验证完成前，保留访问旧数据的途径。

### 核实进程实际使用的 Java {#check-which-java-each-process-uses}

Ambari 3.1.0 需要 JDK 17 或更高版本，但它管理的服务未必支持同一版本。在 3.0.0 上，如果只改 `stack.java.home`，Agent 新收到的命令中，`ambariLevelParams.java_home` 仍可能指向原来的 `java.home`。

例如，现有 BIGTOP 3.3.0 服务使用 Java 8、Ambari 使用 Java 17 时，请核对 `/etc/ambari-server/conf/ambari.properties`：

```properties
java.home=/usr/lib/jvm/java-1.8.0-openjdk
stack.java.home=/usr/lib/jvm/java-1.8.0-openjdk
ambari.java.home=/usr/lib/jvm/java-17-openjdk
```

路径以实际安装位置为准。停机前核对 Server 进程的 JVM 和一条新下发的服务命令。如果实际运行环境与配置不一致，先在 3.0.0 上解决。不要为了一个服务修改全系统的默认 Java。详见 [Java 依赖](./platform/java-dependencies.md)。

## 停止 Ambari 并验证备份 {#maintenance-window}

暂停定时变更，等待后台请求结束。记录主机名、组件分布、配置版本和各 Agent 的最近注册及心跳时间。在**每台**安装了 Agent 的主机上执行以下命令，别漏掉 Server 所在的主机：

```shell
ambari-agent stop
ambari-agent status
```

再停止 Server。保持 PostgreSQL 运行。

```shell
ambari-server stop
ambari-server status
```

备份 Server 的 `/etc/ambari-server` 和 `/var/lib/ambari-server`，并**逐台分别备份** Agent 的 `/etc/ambari-agent` 和 `/var/lib/ambari-agent`。同时保存目录之外的配置链接目标、JDBC 驱动、密钥库和 Agent 身份文件。保留属主、权限、安全标签和符号链接。将这些文件与数据库备份一并妥善保管，切勿作为问题单附件上传。

在 PostgreSQL 管理主机上，将 `BACKUP` 设为新建的受保护目录，`SOURCE_DB` 设为 Ambari 数据库名，`DB_OWNER` 设为数据库属主，`CHECK_DB` 设为尚未使用的新库名。用能还原原属主和授权的数据库账号操作。逐条执行，报错即停。

```shell
umask 077
pg_dump --format=custom --file="$BACKUP/ambari.dump" "$SOURCE_DB"
createdb --template=template0 --owner="$DB_OWNER" "$CHECK_DB"
pg_restore --exit-on-error --single-transaction --dbname="$CHECK_DB" "$BACKUP/ambari.dump"
```

在**原库和验证库**分别执行以下只读查询。把 `ambari` 替换为实际使用的 schema。逐行比较结果，不能只比较总数。发现差异时先解决备份问题，暂不更换 3.0.0 软件包。

```sql
SELECT metainfo_value FROM ambari.metainfo WHERE metainfo_key = 'version';
SELECT cluster_id, cluster_name FROM ambari.clusters ORDER BY cluster_id;
SELECT host_id, host_name FROM ambari.hosts ORDER BY host_id;
SELECT cluster_id, host_id, service_name, component_name
  FROM ambari.hostcomponentdesiredstate ORDER BY 1, 2, 3, 4;
SELECT cluster_id, type_name, version_tag, selected
  FROM ambari.clusterconfig ORDER BY 1, 2, 3;
SELECT user_id, active FROM ambari.users ORDER BY user_id;
```

## 安装软件包并迁移数据库 {#install-the-packages-and-migrate-the-database}

将 `SERVER_RPM` 和 `AGENT_RPM` 设为已核验的本地 RPM 完整路径。以 root 身份运行，确认 DNF 事务没有改动技术栈组件包后再继续。安装后对照原包核对完整的 RPM 版本和发行号。例如，RPM 版本 `3.1.0.0` 对应的数据库版本为 `3.1.0`。

在 Server 主机上执行：

```shell
dnf upgrade "$SERVER_RPM"
rpm -q ambari-server
```

迁移成功前，所有 Agent 先保留 3.0.0 软件包并保持停止。Server 也不要启动。对照备份和现有的 `ambari.properties.rpmsave`（如有）检查安装后的 Server 配置。核对数据库地址、库名、schema 和 JDBC 驱动。不要对现有数据库执行全新安装的初始化流程。

如果改过 `/var/lib/ambari-server/ambari-env.sh`，先与 3.1.0 RPM 中的模板比较。以新模板为准，逐项合并堆大小等本地设置。不要将旧的 `AMBARI_JVM_ARGS` 整段覆盖到新文件中，否则升级程序读取技术栈元数据时可能缺少指定 JAXB 实现等必要选项。

在 Server 主机上指定 Ambari 使用的 JDK，执行数据库迁移。只有在验证过备份可以恢复之后，才能确认备份提示。`--silent` 会跳过这一步确认。

```shell
ambari-server upgrade --ambari-java-home=/usr/lib/jvm/java-17-openjdk
```

启动 Server 之前，确认迁移成功完成、`metainfo` 中的版本为 `3.1.0`，且下列五张表都已存在。以下 PostgreSQL 查询中的 `ambari` 请替换为实际的 schema 名。若 `to_regclass` 返回空值，表示没有找到对应的表。

```sql
SELECT metainfo_value FROM ambari.metainfo WHERE metainfo_key = 'version';
SELECT to_regclass('ambari.datasource'), to_regclass('ambari.board'),
       to_regclass('ambari.board_payload'), to_regclass('ambari.chart_share'),
       to_regclass('ambari.mpack_record');
```

### 迁移中断时怎么办 {#if-the-migration-stops}

保持 Server 停止。一次升级中断时，只创建了 `datasource` 和 `board`。另一次中断时，五张表都已创建，但升级程序在读取技术栈元数据时报错。两次数据库版本仍显示 `3.0.0`，却都不能直接供旧版 Server 使用。

先在 Server 和 PostgreSQL 日志中找出最早的错误。如果 JAXB 读取技术栈元数据时抛出 `ExceptionInInitializerError`，请对照安装包模板核实实际生效的 JVM 参数。`JSONDecodeError: Extra data` 也可能掩盖 `SchemaUpgradeHelper` 更早报出的错误。

另一次演练使用预览构建 `42339c01b724`，程序在建表前就查询了 `mpack_record`，PostgreSQL 报错 `relation "mpack_record" does not exist`。遇到这个问题，**不要手工建表，也不要用同一构建直接重试**。先[恢复到升级前的状态](#rollback)，再用包含修复的构建在独立副本上演练。

## 先启动一台 Agent {#start-one-agent-first}

执行 `ambari-server start` 和 `ambari-server status`。登录后确认原有集群和主机仍在。先在**一台** Agent 主机上安装新包：

```shell
dnf upgrade "$AGENT_RPM"
rpm -q ambari-agent
```

对照备份和 `ambari-agent.ini.old`（如有）检查 `/etc/ambari-agent/conf/ambari-agent.ini`。保留 Agent 原来的主机名。Server 的完整域名必须与其 TLS 证书匹配。如果主机已有可信的 CA 证书和有效的 Agent 证书及密钥，保留这些文件，直接[验证注册](#check-agent-registration)。

### 如果 Agent 没有证书 {#enroll-a-legacy-agent}

有些 3.0.0 主机的 Agent 密钥目录是空的。升级到 3.1.0 后，进程可能启动，但注册失败，提示 `Ambari Server CA certificate is missing or unreadable`。先停止 Agent，检查 CA 路径和访问权限。如果文件存在但不可读，应修正权限，而不是替换文件。

1. 在 Server 主机上，将 `CA_CERT` 设为 CA 公共证书的路径（通常是 `/var/lib/ambari-server/keys/ca.crt`）。将证书指纹与升级前保存的可信副本比较。如果指纹意外变化，先停止操作。

```shell
openssl x509 -in "$CA_CERT" -noout -fingerprint -sha256
```

2. 仅当 Agent 缺少 CA 证书时，才通过可信通道分发**这一份 CA 公共证书**。已配置 `[security] ca_cert_path` 时以该路径为准。RPM 默认路径是 `/var/lib/ambari-agent/keys/ca.crt`。目录只允许 Agent 账号访问（权限 `0700`），公共证书可设为 `0644`。在 Agent 主机上把 `CA_CERT` 设为本地路径，再次核对指纹。
3. 仅当该主机需要签发新证书时，才使用密钥管理系统安全注入 Server 当前的注册口令。默认情况下，Agent 从 `/var/lib/ambari-agent/ambari-env.sh` 读取 `AMBARI_PASSPHRASE`。该文件只允许 Agent 账号读写（权限 `0600`）。不要将口令写入命令行或日志。不要分发 CA 私钥，也不要复制其他主机的身份文件。

### 验证注册 {#check-agent-registration}

执行 `ambari-agent start`。如果进行了证书注册，确认临时口令条目已移除，检查时不要输出口令。将 `AGENT_CERT` 设为本机新签发的证书路径，使用可信 CA 验证：

```shell
openssl verify -CAfile "$CA_CERT" "$AGENT_CERT"
```

对照备份确认主机的 `host_id` 未变。调用 `GET /api/v1/hosts/{hostName}`，请求 `Hosts/last_registration_time` 和 `Hosts/last_heartbeat_time`。注册时间应晚于升级前。至少间隔一个心跳周期读取两次心跳时间，确认第二次更晚。不要通过删除主机再重新添加来解决注册问题。

分批升级并启动其他 Agent，逐台重复上述检查。演练时，再重启一次 Server 和 Agent，确认各主机沿用原来的身份重新连接，不需要再次注入注册口令。

## 验收升级后的集群 {#acceptance-checks}

- 对照备份核对主机 ID、组件分布和用户权限。确认原有配置版本全部保留。升级可能新增一条 `cluster-env` 版本，因此要逐条核对旧记录、检查新生效的版本，不能只比较总数。
- 重跑升级前的服务检查和业务操作，核实请求及其任务状态、文件内容和作业结果。使用 HA 或 Kerberos 的集群还应核实主备角色，并以原有身份验证访问权限。
- 使用用户平时访问的地址打开 [React 界面](./frontend/react-ui.md)，验证登录和只读权限。如果部署了 [VictoriaMetrics](./monitoring/deployment.md)，确认每台主机都有新样本，仪表盘能查到当前数据。

## 回退到 3.0.0 {#rollback}

恢复数据库前，不要启动任何 3.0.0 进程。继续暂停定时任务。保存错误和脱敏日志，先停已经启动的 Agent，再停 Server。请 DBA 确认没有连接仍在使用 Ambari 数据库，并阻止客户端自动重连。不要修改 `metainfo` 或手工删表来撤销迁移。

### 将 PostgreSQL 备份恢复到独立数据库 {#restore-postgresql-to-a-separate-database}

如果执行过迁移，或无法确认迁移进度，将升级前的备份恢复到新库。为 `RECOVERY_DB` 指定一个未使用的库名。

```shell
createdb --template=template0 --owner="$DB_OWNER" "$RECOVERY_DB"
pg_restore --exit-on-error --single-transaction --dbname="$RECOVERY_DB" "$BACKUP/ambari.dump"
```

重复[备份验证](#maintenance-window)，对照原库检查记录、表结构、属主、角色成员关系和授权。单库备份不包含 PostgreSQL 角色。尤其是手工创建恢复库时，还要单独核对数据库级权限。

**只有部署环境允许时**，DBA 才能通过重命名切换数据库。以单机 PostgreSQL 为例，连接到管理库 `postgres`，而不是要改名的两个数据库。以下示例中，原库名为 `ambari`，已验证的副本为 `ambari_recovery`，`ambari_failed` 尚未被占用。请替换为实际名称。

```sql
SELECT datname, count(*) FROM pg_stat_activity
 WHERE datname IN ('ambari', 'ambari_recovery') GROUP BY datname;
```

查询返回任何记录都说明仍有连接，先处理这些连接。继续阻止客户端自动重连，逐条执行以下语句。第一条会保留故障库供排查。如果任一语句失败，保持 Ambari 停止，核实实际库名后再处理。

```sql
ALTER DATABASE ambari RENAME TO ambari_failed;
ALTER DATABASE ambari_recovery RENAME TO ambari;
```

托管数据库或带复制的环境应按 DBA 制定的恢复流程操作。允许 Ambari 重新连接前，确认 JDBC 地址实际指向恢复后的 3.0.0 数据库。

### 恢复软件包和主机文件 {#restore-the-packages-and-host-files}

将 `OLD_SERVER_RPM` 和 `OLD_AGENT_RPM` 设为升级前保存的原版 3.0.0 RPM 完整路径。以下命令使用离线包，所需依赖须在本机备齐。先在 Server 主机上执行：

```shell
dnf --disablerepo='*' downgrade "$OLD_SERVER_RPM"
rpm -q ambari-server
```

在**每台已升级 Agent 的主机**上执行以下命令，包括同时安装了 Agent 的 Server 主机。如果数据库迁移失败时还没有更换任何 Agent 包，跳过这一步。

```shell
dnf --disablerepo='*' downgrade "$OLD_AGENT_RPM"
rpm -q ambari-agent
```

在进程仍停止时，恢复[升级前备份](#maintenance-window)的 Server 和 Agent 目录，同时恢复属主、权限和安全标签。每台 Agent 都要恢复到本机原有的文件。不要将旧版 Python 库覆盖到新版软件包中。

依次启动 3.0.0 Server、一台 Agent、其余 Agent。核对主机 ID、组件分布、配置历史和用户权限。演练时，确认只读用户可以查询服务详情（HTTP 200），但不能提交服务变更（HTTP 403）。核对 HDFS 文件的 ID 和校验值，再提交一个**新的** YARN 作业，等最终状态为 `SUCCEEDED` 后再恢复定时任务。

恢复 Ambari 元数据不等于恢复业务数据。保留 HDFS 和各服务的数据目录，不要重新初始化。

## 参考 {#references}

[UpgradeCatalog310](https://github.com/apache/ambari/blob/42339c01b724168a0f7724da8ac743e88ec9602c/ambari-server/src/main/java/org/apache/ambari/server/upgrade/UpgradeCatalog310.java) 定义了此次升级涉及的元数据变更。原有监控数据的处理方式请参阅[监控迁移指南](./monitoring/migration.md)。
