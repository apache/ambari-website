---
title: Upgrade Ambari 3.0.0 to 3.1.0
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

# Upgrade Ambari Server and Agents from 3.0.0 to 3.1.0 {#plan-the-310-upgrade}

This procedure upgrades Ambari, not the Hadoop stack. The examples use Rocky Linux 8 RPMs and a dedicated PostgreSQL database. Keep the existing stack version, service accounts and data directories. Stopping Ambari does not stop running services, but you won't be able to manage them through Ambari during the upgrade.

Before you replace an RPM, prove that you can [restore 3.0.0](#rollback). A package downgrade cannot reverse the database migration.

## Before the maintenance window {#before-the-maintenance-window}

Keep the exact 3.0.0 RPMs and their dependencies. Stage matching Server and Agent packages from one [3.1.0 build](./release-baseline.md). Verify their signatures, versions and architecture. Check the [Python runtime](./platform/python-runtime.md) and [RPM requirements](./platform/rpm-packaging.md) on every host. On Rocky 8, `python3` may not be the interpreter the Agent needs.

Check that the **existing** stack repository still works. For example, a BIGTOP 3.3.0 HDFS installation can require `ranger_3_3_0-hdfs-plugin` even if Ranger authorization is disabled. Resolve missing packages before the outage; enabling Ranger is not the fix.

Record a successful service check and a workload you can repeat, such as checking the file ID and checksum of an existing HDFS file and submitting a small YARN job. If you use Ambari Metrics System (AMS), review the [monitoring migration](./monitoring/migration.md) first. The schema upgrade neither imports historical samples nor converts widgets. Keep the old read path until you've verified the replacement.

### Check which Java each process uses {#check-which-java-each-process-uses}

Ambari 3.1.0 needs JDK 17 or later. That does not mean the services it manages can run on the same JDK. On 3.0.0, changing only `stack.java.home` can leave `ambariLevelParams.java_home` in Agent commands pointing at the old `java.home`.

For a BIGTOP 3.3.0 installation that already runs its services on Java 8 and Ambari on Java 17, check these settings in `/etc/ambari-server/conf/ambari.properties`:

```properties
java.home=/usr/lib/jvm/java-1.8.0-openjdk
stack.java.home=/usr/lib/jvm/java-1.8.0-openjdk
ambari.java.home=/usr/lib/jvm/java-17-openjdk
```

Use your installed paths. Check the Server JVM and a newly issued service command before the outage. If they disagree with the settings, resolve that on 3.0.0 first. Do not change the system-wide Java default to fix one service. See [Java dependencies](./platform/java-dependencies.md).

## Stop Ambari and verify the backup {#maintenance-window}

Pause scheduled changes and wait for background requests to finish. Record hostnames, component assignments, configuration versions and the last Agent registration and heartbeat times. Stop the Agent on **every** host, including the Server host if it runs an Agent:

```shell
ambari-agent stop
ambari-agent status
```

Then stop the Server. Keep PostgreSQL running.

```shell
ambari-server stop
ambari-server status
```

Back up `/etc/ambari-server` and `/var/lib/ambari-server` on the Server, and `/etc/ambari-agent` and `/var/lib/ambari-agent` **separately for each host**. Include any external configuration targets, JDBC drivers, keystores and Agent identity files. Preserve ownership, permissions, labels and symlinks. Store these files securely with the database dump; never attach them to an issue.

On a PostgreSQL administration host, set `BACKUP` to a new protected directory, `SOURCE_DB` to the Ambari database, `DB_OWNER` to its owner and `CHECK_DB` to a new, unused database name. Use an account that can restore the original ownership and grants. Run each command separately and stop on error.

```shell
umask 077
pg_dump --format=custom --file="$BACKUP/ambari.dump" "$SOURCE_DB"
createdb --template=template0 --owner="$DB_OWNER" "$CHECK_DB"
pg_restore --exit-on-error --single-transaction --dbname="$CHECK_DB" "$BACKUP/ambari.dump"
```

Run the following read-only queries against **both** databases. Substitute your schema for `ambari`. Compare the rows, not just the counts. If any differ, keep the 3.0.0 packages and resolve the backup problem before proceeding.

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

## Install the packages and migrate the database {#install-the-packages-and-migrate-the-database}

Set `SERVER_RPM` and `AGENT_RPM` to the verified local RPM paths. Run as root. Check the DNF transaction for stack changes before accepting it. Compare the full installed RPM version and release with the staged packages. For example, an RPM version of `3.1.0.0` corresponds to schema version `3.1.0`.

On the Server:

```shell
dnf upgrade "$SERVER_RPM"
rpm -q ambari-server
```

Keep all Agents on 3.0.0 and stopped until the migration succeeds. Leave the Server stopped too. Compare the installed Server configuration with your backup and `ambari.properties.rpmsave` if present. Check the database host, database name, schema and JDBC driver. Do not run a fresh setup against the existing database.

If you customized `/var/lib/ambari-server/ambari-env.sh`, compare it with the template in the 3.1.0 RPM. Start with the new template and reapply your local settings, such as heap size. Copying the old `AMBARI_JVM_ARGS` wholesale can remove options the upgrade helper needs to read stack metadata, including the JAXB provider selection.

On the Server, use the Ambari JDK for the database migration. Confirm the backup prompt only after testing the restore. The `--silent` option skips that safeguard.

```shell
ambari-server upgrade --ambari-java-home=/usr/lib/jvm/java-17-openjdk
```

Before starting the Server, confirm that the migration completed successfully, `metainfo` reports `3.1.0`, and all five tables below exist. On PostgreSQL, substitute your schema name for `ambari`. A null result from `to_regclass` means the table was not found.

```sql
SELECT metainfo_value FROM ambari.metainfo WHERE metainfo_key = 'version';
SELECT to_regclass('ambari.datasource'), to_regclass('ambari.board'),
       to_regclass('ambari.board_payload'), to_regclass('ambari.chart_share'),
       to_regclass('ambari.mpack_record');
```

### If the migration stops {#if-the-migration-stops}

Keep the Server stopped. In one interrupted upgrade, only `datasource` and `board` had been created. In another, all five tables existed when the helper failed to read stack metadata. Both databases still reported `3.0.0`. Neither was safe to use with the old Server.

Check the Server and PostgreSQL logs for the first failure. If `ExceptionInInitializerError` occurs while JAXB reads stack metadata, compare the effective JVM options with the package template. `JSONDecodeError: Extra data` can also mask an earlier error from `SchemaUpgradeHelper`.

In a separate rehearsal, preview build `42339c01b724` queried `mpack_record` before creating the table. PostgreSQL reported `relation "mpack_record" does not exist`. If you hit this failure, **do not create the table by hand or rerun the same build**. [Restore the checkpoint](#rollback) and rehearse a build containing the fix on a separate copy first.

## Start one Agent first {#start-one-agent-first}

Run `ambari-server start` and `ambari-server status`. Sign in and check that the original cluster and hosts are present. On **one** Agent host, install the new package:

```shell
dnf upgrade "$AGENT_RPM"
rpm -q ambari-agent
```

Compare `/etc/ambari-agent/conf/ambari-agent.ini` with the backup and `ambari-agent.ini.old` if present. Keep the Agent's original hostname. The Server FQDN must match its TLS certificate. If the host already has a trusted CA and a valid Agent certificate and key, keep them and [check registration](#check-agent-registration).

### If the Agent has no certificate {#enroll-a-legacy-agent}

Some 3.0.0 hosts have no files in the Agent key directory. On 3.1.0, the process may start but fail to register with `Ambari Server CA certificate is missing or unreadable`. Stop the Agent. Check the configured CA path and permissions first. If the file is present but unreadable, fix access rather than replacing it.

1. On the Server, set `CA_CERT` to the public CA certificate (normally `/var/lib/ambari-server/keys/ca.crt`). Compare its fingerprint with the trusted pre-upgrade copy. If it changed unexpectedly, stop.

```shell
openssl x509 -in "$CA_CERT" -noout -fingerprint -sha256
```

2. If the CA is absent on the Agent, transfer **only the public CA certificate** over a trusted channel. Honor `[security] ca_cert_path` if configured. The default RPM location is `/var/lib/ambari-agent/keys/ca.crt`. Restrict the directory to the Agent account (mode `0700`); the public certificate may use `0644`. Repeat the fingerprint check on the Agent with `CA_CERT` set to its local path.
3. Only if this host needs a new certificate, use your secret manager to supply the Server's current enrollment passphrase. By default the Agent reads `AMBARI_PASSPHRASE` from `/var/lib/ambari-agent/ambari-env.sh`. Limit access to the Agent account (`0600`). Do not put the value on the command line or in logs. Never distribute the CA private key or copy another Agent's identity.

### Check registration {#check-agent-registration}

Run `ambari-agent start`. If the Agent enrolled, verify that the temporary passphrase entry was removed without printing its value. Set `AGENT_CERT` to this host's issued certificate and verify it against the trusted CA:

```shell
openssl verify -CAfile "$CA_CERT" "$AGENT_CERT"
```

Compare the host's `host_id` with the backup. In `GET /api/v1/hosts/{hostName}`, request `Hosts/last_registration_time` and `Hosts/last_heartbeat_time`. Registration must be newer than before the upgrade. Read the heartbeat twice, at least one heartbeat interval apart, and confirm it advances. Do not delete and re-add a host to fix registration.

Upgrade and start the remaining Agents in batches. Repeat these checks on every host. In rehearsal, restart the Server and Agents once more. Check that each Agent reconnects with its existing identity without another enrollment passphrase.

## Check the upgraded cluster {#acceptance-checks}

- Compare host IDs, component assignments and user access with the backup. Verify that every previous configuration version is still present. An upgrade can add a new `cluster-env` version, so compare the old records and review the new active version rather than just counting rows.
- Run the same service check and workload as before. Verify the request and its tasks, the file contents and the job result. For HA or Kerberos clusters, verify the active roles and access with the expected principals.
- Open the [React interface](./frontend/react-ui.md) through the URL users normally visit. Verify sign-in and read-only access. For [VictoriaMetrics](./monitoring/deployment.md), check that each host reports fresh samples and a dashboard query returns current data.

## Rollback {#rollback}

Restore the database before starting any 3.0.0 process. Keep scheduled jobs paused. Save the error and redacted logs, then stop any Agents you restarted, followed by the Server. Have the DBA confirm that nothing is connected to the Ambari database or can reconnect. Do not change `metainfo` or drop individual tables to undo the migration.

### Restore PostgreSQL to a separate database {#restore-postgresql-to-a-separate-database}

If the migration ran or its outcome is uncertain, restore the pre-upgrade dump into a new database. Set `RECOVERY_DB` to an unused name.

```shell
createdb --template=template0 --owner="$DB_OWNER" "$RECOVERY_DB"
pg_restore --exit-on-error --single-transaction --dbname="$RECOVERY_DB" "$BACKUP/ambari.dump"
```

Repeat the [backup checks](#maintenance-window). Compare the rows, schema, ownership, role memberships and grants with the original. A dump of one database does not back up PostgreSQL roles. Check database-level privileges separately, especially when restoring into a database you created yourself.

The DBA can switch databases by name **only if the deployment allows it**. For example, on a standalone PostgreSQL server, connect to the `postgres` maintenance database, not to either database being renamed. Here the original database is `ambari`, the verified copy is `ambari_recovery`, and the name `ambari_failed` is unused. Substitute your actual names.

```sql
SELECT datname, count(*) FROM pg_stat_activity
 WHERE datname IN ('ambari', 'ambari_recovery') GROUP BY datname;
```

If the query returns any rows, stop and resolve those connections. With reconnects still blocked, run the statements one at a time. The first preserves the failed database for diagnosis. If either statement fails, leave Ambari stopped and check the database names before proceeding.

```sql
ALTER DATABASE ambari RENAME TO ambari_failed;
ALTER DATABASE ambari_recovery RENAME TO ambari;
```

For a managed or replicated database, use the DBA's recovery procedure instead. Verify that the JDBC endpoint now reaches the restored 3.0.0 schema before allowing Ambari to reconnect.

### Restore the packages and host files {#restore-the-packages-and-host-files}

Set `OLD_SERVER_RPM` and `OLD_AGENT_RPM` to the full paths of the exact 3.0.0 RPMs you saved. These offline commands assume their dependencies are available locally. Start on the Server:

```shell
dnf --disablerepo='*' downgrade "$OLD_SERVER_RPM"
rpm -q ambari-server
```

Run the next command on **every host whose Agent was upgraded**, including the Server host if applicable. Skip it if the migration failed before you changed any Agent packages.

```shell
dnf --disablerepo='*' downgrade "$OLD_AGENT_RPM"
rpm -q ambari-agent
```

With the processes still stopped, restore the Server and Agent directories saved [before the upgrade](#maintenance-window), including their ownership, permissions and labels. Restore each Agent's own files to its original host. Do not overlay old Python libraries on the new packages.

Start the 3.0.0 Server, then one Agent, then the rest. Compare host IDs, component assignments, configuration history and access rights. In rehearsal, confirm that a read-only user can retrieve service details (HTTP 200) but cannot submit a service change (HTTP 403). Recheck the HDFS file ID and checksum and submit a **new** YARN job. Wait for its final status to be `SUCCEEDED` before resuming scheduled work.

Restoring Ambari metadata does not restore application data. Leave HDFS and the service data directories intact.

## References {#references}

[UpgradeCatalog310](https://github.com/apache/ambari/blob/42339c01b724168a0f7724da8ac743e88ec9602c/ambari-server/src/main/java/org/apache/ambari/server/upgrade/UpgradeCatalog310.java) defines the metadata changes for this upgrade. See [the monitoring migration](./monitoring/migration.md) for the separate decision about existing metrics data.
