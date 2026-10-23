# PostgreSQL

## Purpose

PostgreSQL stores long-term application memory and structured monitoring records. Each AI application connects with its own PostgreSQL role, matching its Unix account. Database, schema, table, and sequence privileges define which data an application can access.

Applications use Unix-socket peer authentication, so they do not need stored database passwords. The `postgres` role is reserved for administration and is not configured as an application role.

## Current host setup

State checked on **2026-10-23**:

- Ubuntu 24.04.5 LTS runs PostgreSQL **16.15** and `pgvector` **0.6.0**.
- PostgreSQL listens on `localhost:5432` and its Unix socket at `/var/run/postgresql`.
- Unix-socket connections use peer authentication for named application roles.
- TCP connections to `127.0.0.1` and `::1` use SCRAM-SHA-256.
- `pg_ident.conf` has no active mappings; matching Unix and database role names make mappings unnecessary.
- Application roles can log in but have no superuser, role-creation, database-creation, replication, or row-security-bypass attributes.
- `postgres` is the only superuser among the application and operator roles.

The PostgreSQL configuration snapshots and reference SQL files are kept in `/root/sebuntai-infra/postgres/`:

- [`postgresql.conf`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/postgresql.conf)
- [`pg_hba.conf`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/pg_hba.conf)
- [`pg_ident.conf`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/pg_ident.conf)
- [Cluster bootstrap reference](https://github.com/SebuntAI/infrastructure/blob/main/postgres/schema.sql)
- [Read-only inspection queries](https://github.com/SebuntAI/infrastructure/blob/main/postgres/inspect.sql)

They correspond to `/etc/postgresql/16/main/`. Compare the repository copy with the target host before installing it. Reload PostgreSQL after authentication-rule changes; settings marked as restart-required in `postgresql.conf` need a controlled service restart.

Application connection strings that specify only `dbname=...`, or explicitly use `/var/run/postgresql`, select the local socket and peer authentication. Using `127.0.0.1` selects the TCP/SCRAM rule and requires password authentication.

## Databases and tables

| Database | Database owner | Application tables | Table owner | Extensions |
|---|---|---|---|---|
| `assistant` | `postgres` | `threads`, `requests`, `responses` | `assistant` | `vector` |
| `assistant_cmd_monitoring` | `postgres` | `command_execution_events` | `assistant_cmd_monitoring` | — |
| `assistant_web_monitoring` | `postgres` | `web_activity_events`, `web_activity_analyses`, `web_activity_content_chunks` | `assistant_web_monitoring` | `vector` |
| `system_resources_monitoring` | `postgres` | `resource_samples` | `system_resources_monitoring` | — |
| `tux` | `human` | `threads`, `requests`, `responses` | `human` | `vector` |

The system `postgres` database is present for PostgreSQL administration. Its database ACL currently has PostgreSQL's default `PUBLIC CONNECT` privilege, while the application's specific local peer rules do not name this database. All AI roles currently have no database password, and application code uses the local socket; the generic loopback SCRAM rule therefore cannot authenticate these roles today. Revoke `CONNECT` from `PUBLIC` and grant it only to administration identities if application roles receive passwords or a broader connection path is introduced.

The `assistant` database has the expected conversation tables and the `vector` extension, but there is currently no `db/schema.sql` in the Assistant source repository or `/opt-ai/assistant/db/`. The database has live tables without a checked-in canonical schema source. Add and review one before relying on repeatable schema provisioning or migration.

## Access model

| Role | Own application tables | Other applications' tables | `human` |
|---|---|---|---|
| `assistant` | CRUD in `assistant` | Read-only access to command monitoring, web monitoring, system resources, and Tux | CRUD on all application tables |
| `assistant_cmd_monitoring` | CRUD in its database | No application-table access | CRUD on all application tables |
| `assistant_web_monitoring` | CRUD in its database | No application-table access | CRUD on all application tables |
| `system_resources_monitoring` | CRUD in its database | No application-table access | CRUD on all application tables |
| `tux` | CRUD on Tux tables | No application-table access | CRUD on all application tables |
| `human` | — | CRUD on all application tables | — |

Application roles own their tables in their own databases, except for Tux. `assistant` receives explicit `SELECT` grants on other applications' tables and no write grants on them. `human` receives explicit CRUD grants. Sequence privileges are separate from table privileges and are granted where generated identifiers require them.

Tux is a deliberate ownership exception: the `tux` database and its tables are owned by `human`; the `tux` role receives CRUD table and sequence grants. This keeps the Tux service role from owning the database itself.

The `reports` application currently runs as `human` and queries monitoring databases using the `human` database role. There is no separate `reports` PostgreSQL role or database. The planned workflow that dispatches report queries through the matching monitoring identity has not replaced the current human-based path.

### Administrative privilege caveat

The `assistant` PostgreSQL role itself is unprivileged. However, the Assistant Unix account has intentional `NOPASSWD: ALL` sudo access. It can therefore run commands as the Unix `postgres` account and use peer authentication as the PostgreSQL superuser. The database grants do not confine Assistant while that sudo authority remains available. This is an operating-system privilege path, separate from the grants on the `assistant` database role.

## Authentication and access rules

`/etc/postgresql/16/main/pg_hba.conf` defines the connection policy. Its local rules use `peer`, which checks the connecting process's Unix identity. Role and Unix account names match for the application logins.

The current policy allows:

- `human` to authenticate locally as `human`; database and object grants determine the available operations.
- Each application identity to authenticate as its matching role to its own database.
- `assistant` to authenticate as `assistant` to the other agent databases where it has read grants, including Tux's database.
- TCP connections from loopback addresses only, using SCRAM-SHA-256.

PostgreSQL evaluates `pg_hba.conf` rules in order. Authentication does not grant database or table access by itself; database ACLs, schema ACLs, and table/sequence ACLs must also permit the operation.

Inspect the parsed rules and check for errors with the read-only queries in [`postgres/inspect.sql`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/inspect.sql).

After editing `pg_hba.conf`, reload the configuration without rebooting:

```sh
sudo pg_ctlcluster 16 main reload
```

## Installing PostgreSQL packages

On Ubuntu 24.04, install the server, client tools, and `pgvector` extension package:

```sh
sudo apt update
sudo apt install postgresql-16 postgresql-client-16 postgresql-16-pgvector
```

The `postgresql-16-pgvector` package installs the extension files. The cluster bootstrap reference [`postgres/schema.sql`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/schema.sql) creates `vector` in the `assistant`, `assistant_web_monitoring`, and `tux` databases as the administrative role. Do not grant superuser or extension-management privileges to application roles.

## Provisioning a database

The cluster-level role, database, database-grant, schema-access, and extension reference is [`postgres/schema.sql`](https://github.com/SebuntAI/infrastructure/blob/main/postgres/schema.sql). It is intended for a fresh PostgreSQL cluster; it is not idempotent and must not be rerun against an existing cluster. Review it and adjust for the target host before use. It does not create application tables.

Application table definitions and table/sequence grants remain with their respective application repositories:

- [Command monitoring schema](https://github.com/SebuntAI/assistant_cmd_monitoring/blob/main/db/schema.sql)
- [Web monitoring schema](https://github.com/SebuntAI/assistant_web_monitoring/blob/main/db/schema.sql)
- [System resources schema](https://github.com/SebuntAI/system_resources_monitoring/blob/main/db/schema.sql)
- [Tux schema](https://github.com/SebuntAI/tux/blob/main/db/schema.sql)

Apply non-destructive application schemas as the matching Unix and PostgreSQL role. Tux is an ownership exception: apply its schema as Unix/PostgreSQL role `human`, which owns the database and tables, not as `tux`.

Review schemas before applying them. Tux's `db/schema.sql` deliberately runs `DROP TABLE IF EXISTS threads, requests, responses;` because Tux is still a work in progress and this command resets its database. Applying that schema deletes Tux's existing long-term memory tables and their data. Back up any data that should be retained first.

## Connecting and inspecting

Connect with the matching Unix identity to use peer authentication:

```sh
sudo -u assistant psql -X --dbname assistant
sudo -u assistant psql -X --dbname assistant_web_monitoring
sudo -u assistant_cmd_monitoring psql -X --dbname assistant_cmd_monitoring
sudo -u human psql -X --dbname tux
```

Use `postgres` for administrative inspection, not application queries:

```sh
sudo -u postgres psql -X -P pager=off -c '\du+'
sudo -u postgres psql -X -P pager=off -c '\l+'
sudo -u postgres psql -X -d assistant_web_monitoring \
  -P pager=off -c '\dt+ public.*' -c '\dp public.*' -c '\dx'
```

`\du+` shows role attributes, `\l+` shows database owners and ACLs, `\dp` shows table and sequence privileges in the selected database, and `\dx` lists installed extensions.

To validate the access boundary, connect as `assistant` to another agent's database and issue a `SELECT`. A write attempt should be denied by PostgreSQL. Check both the role's effective privileges and its authentication path; a successful login alone does not prove least-privilege access.

## Backups and recovery

Take a database dump before destructive schema changes or upgrades. Custom-format dumps can be restored with `pg_restore`:

```sh
sudo install -d -o postgres -g postgres -m 0700 /var/backups/postgresql
sudo -u postgres pg_dump --format=custom \
  --file=/var/backups/postgresql/tux.dump tux
```

Use a unique backup filename for each dump. Review the target database carefully before restoring; a restore can replace or add database objects and data. Restrict backup access because dumps contain application memory and monitoring records.

## Current gaps

- The Assistant database has live tables but no canonical `assistant/db/schema.sql` in the checked-out source or runtime tree.
- Application schema files are source assets and are not automatically executed by PostgreSQL or at application startup.
- The monitoring databases grant `human` CRUD. The current reports client uses the `human` role; dispatch under monitoring identities is planned, not deployed.
- The Assistant account's unrestricted sudo access can assume the Unix `postgres` identity, bypassing the least-privilege boundary of its ordinary PostgreSQL role.
- The `postgres` maintenance database retains its default `PUBLIC CONNECT` ACL. AI roles have no passwords at present, but the generic loopback SCRAM rule would match them if passwords were later added.
- PostgreSQL grants govern database operations; SELinux and filesystem permissions separately govern access to local sockets, configuration files, and schema sources.

## Related pages

- [[Isolation Architecture]] — application identities and data boundaries.
- [[Unix accounts]] — Unix identities and administrative access.
- [[Filesystem layout]] — database configuration and application schema locations.
- [[Monitoring and reports]] — monitoring records and report data flows.
- [[Roadmap]] — outstanding database and reporting work.
