# Repository guidance

This repository is an infrastructure/deployment project, not an application source tree. It contains Docker Compose stacks for Wazuh and for TheHive/Cortex. There is no package build, unit-test suite, or application linter in the repository.

## Working directories

Run Docker Compose and stack scripts from the directory containing `docker-compose.yml`:

- Wazuh: `wazuh/single-node/`
- TheHive: `thehive_cortex/prod1-thehive/`
- Cortex: `thehive_cortex/prod1-cortex/`

The shell scripts use relative paths such as `./scripts`, `./.env`, and `./thehive/config`; invoking them from another directory will not initialize or reset the intended stack.

## Build, validation, and lifecycle commands

Validate a stack without starting containers:

```bash
cd wazuh/single-node
docker compose config --quiet

cd ../../thehive_cortex/prod1-thehive
docker compose config --quiet

cd ../prod1-cortex
docker compose config --quiet
```

The Docker Compose plugin and Docker daemon are required. The three TheHive/Cortex stack READMEs require Docker Engine >=23.0.15 and Docker Compose >=2.20.2.

Initialize a TheHive or Cortex stack once, from its stack directory:

```bash
bash ./scripts/check_permissions.sh
bash ./scripts/init.sh
docker compose up -d
```

`init.sh` generates `.env`, UID/GID values, the application secret and index configuration, and Nginx certificates if custom certificates are not supplied. It is interactive.

Initialize Wazuh first with a root-owned host setting, then generate certificates and start the stack:

```bash
cd wazuh/single-node
sudo sysctl -w vm.max_map_count=262144
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Common service checks:

```bash
docker compose ps
docker compose logs --tail=100
docker compose logs --tail=100 <service-name>
docker compose up -d <service-name>
docker compose down
```

There is no single-unit-test command. The nearest targeted validation is `docker compose config --quiet`; service health can be checked with `docker compose ps` and the health endpoints/log tail shown in the Compose files.

No repository-wide lint command is configured. Where shell changes are made, validate only the affected script explicitly, for example:

```bash
bash -n ./scripts/init.sh
bash -n ./scripts/reset.sh
```

Reset and backup/restore operations are destructive or stateful:

- `bash ./scripts/reset.sh` stops the stack and deletes application data, generated configuration, certificates, and `.env`.
- `bash ./scripts/backup.sh` performs a cold backup and restarts the stack.
- `bash ./scripts/restore.sh` restores a cold backup and requires the services to be stopped.

Read each script's usage block before using backup or restore.

## Architecture

- `wazuh/single-node/` runs Wazuh Manager, Wazuh Indexer/OpenSearch, and Wazuh Dashboard with TLS certificates mounted under `config/wazuh_indexer_ssl_certs/`.
- `thehive_cortex/prod1-thehive/` runs Cassandra, Elasticsearch, TheHive, and Nginx. Cassandra stores application records, Elasticsearch indexes data, and Nginx terminates TLS on port 8443 and proxies to TheHive.
- `thehive_cortex/prod1-cortex/` runs Elasticsearch, Cortex, and Nginx. Cortex mounts the Docker socket and executes analyzers/responders as containers; it also uses the host-side job directory configured in `.env`.
- The TheHive and Cortex stacks are independent Compose projects despite sharing `thehive_cortex/versions.env`. They are not joined by a shared Compose network.

Thehive/Cortex container dependencies are health-gated: Cassandra and Elasticsearch must become healthy before TheHive starts, and Elasticsearch must become healthy before Cortex starts. Compose healthchecks and published ports are the primary runtime contract.

## Configuration conventions

- `thehive_cortex/versions.env` is the shared image-version source for Cassandra, Elasticsearch, TheHive, Cortex, and Nginx. Changes affect both stacks and must be tested against both Compose files.
- Each stack has `dot.env.template`; `init.sh` replaces placeholders, writes `.env`, adds UID/GID, appends `versions.env`, and adds stack-specific Nginx settings.
- Keep secrets and runtime credentials out of documentation and diffs. `.env`, `secret.conf`, generated `index.conf`, private keys, and certificate material may be tracked in this checkout, but must be treated as sensitive deployment state.
- Edit template/application files rather than generated state when possible:
  - TheHive: `thehive/config/application.conf`, `index.conf.template`, `secret.conf.template`
  - Cortex: `cortex/config/application.conf`, `index.conf.template`, `secret.conf.template`
- The directories `cassandra/data`, `cassandra/logs`, `elasticsearch/data`, `elasticsearch/logs`, `thehive/data`, `thehive/logs`, `cortex/logs`, and job directories contain runtime state. Do not manually edit or clean them except through the documented scripts or a deliberate backup/reset procedure.
- Nginx custom certificates belong in `certificates/server.crt`, `certificates/server.key`, and `certificates/ca.pem`. `init.sh` copies them to `nginx/certs`; without all three files it creates a self-signed certificate.
- Preserve the documented ownership and modes: directories 750, regular stack files 644, and scripts 755. `check_permissions.sh` and `init.sh` enforce or offer to fix these modes.
