# Deploy Wazuh Docker in single node configuration

> [!WARNING]
> This directory contains the retained Wazuh 4.14 deployment for rollback. The active Wazuh 5.0.0 deployment is in `../single-node-v5/`. Do not run both deployments together because they publish the same host ports. Do not use `docker compose down -v`; the 4.x volumes are the rollback copy.

This deployment is defined in the `docker-compose.yml` file with one Wazuh manager containers, one Wazuh indexer containers, and one Wazuh dashboard container. It can be deployed by following these steps: 

1) Increase max_map_count on your host (Linux). This command must be run with root permissions:
```
$ sysctl -w vm.max_map_count=262144
```
2) Run the certificate creation script:
```
$ docker compose -f generate-indexer-certs.yml run --rm generator
```
3) Start the environment with docker compose:

- In the foregroud:
```
$ docker compose up
```
- In the background:
```
$ docker compose up -d
```

The environment takes about 1 minute to get up (depending on your Docker host) for the first time since Wazuh Indexer must be started for the first time and the indexes and index patterns must be generated.

## Send Wazuh alerts to TheHive

The Wazuh manager can submit alerts to TheHive using its REST API. The stacks stay in separate Compose projects; only the Wazuh manager and TheHive service share the external Docker network `thehive-wazuh`.

1. Create the shared network once:

   ```bash
   docker network create thehive-wazuh
   ```

2. From `thehive_cortex/prod1-thehive/`, start TheHive with `docker compose up -d`, then create an API key for a dedicated TheHive service account.
3. Store the API key in `wazuh/single-node/.env` (this local file is git-ignored) and restrict access:

   ```dotenv
   THEHIVE_API_KEY=your_thehive_api_key
   ```

   ```bash
   chmod 600 .env
   ```

4. From `wazuh/single-node/`, apply the updated manager configuration:

   ```bash
   docker compose up -d wazuh.manager
   ```

The Wazuh integration creates TheHive alerts from Wazuh JSON alerts. Check the manager logs and TheHive Alerts page to confirm delivery. Do not put API keys in the tracked manager XML or commit the local `.env` file.
