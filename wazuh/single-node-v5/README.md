# Wazuh 5.0.0 single-node migration

This deployment uses the official Wazuh Docker 5.0.0 Compose definition, with the Wazuh indexer connected to the external `thehive-wazuh` network for notifications to TheHive. The existing Wazuh 4.14 stack under `../single-node/` is kept separate for migration and rollback.

## Run the active deployment

The manager, indexer, and dashboard use the same Wazuh version, `5.0.0`. Run commands from this directory:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

The dashboard is available at `https://<WAZUH_HOST>/`. Log in as `admin`; the generated password is in `config/credentials/indexer.env`. `docker compose down` stops the services but preserves their named volumes. Never use `docker compose down -v` unless intentionally deleting all Wazuh 5 data.

## Retained 4.x data and TheHive notifications

Wazuh 4.x alert history was restored under `restored-wazuh-alerts-4.x-*`; create a matching index pattern with `timestamp` as its time field to view it. The original 4.x volumes and snapshot remain under `../single-node/` for rollback; do not remove them until migration is accepted.

Wazuh 5 has no manager `<integration>` blocks or custom integration scripts. The old `custom-w2thive` integration is not active in this deployment. After TheHive is available, recreate the integration with a Notifications custom-webhook channel and an Alerting monitor. The channel can use `http://thehive:9000/api/alert` with an `Authorization: Bearer ...` header; only the Wazuh indexer and TheHive need the shared `thehive-wazuh` network. OpenSearch stores channel headers in plain text, so use a dedicated TheHive API key and restrict access to the indexer configuration.

## Prepare the new deployment

Run commands from this directory. Keep the existing Wazuh 4.14 stack running until its alert snapshot and agent identity export are ready. Do not use `docker compose down -v`; it deletes persistent data.

Set a distinct Compose project name and use a temporary dashboard port while both deployments are present:

```bash
cat > .env <<'EOF'
COMPOSE_PROJECT_NAME=wazuh-5
WAZUH_DASHBOARD_PORT=4443
INDEXER_HEAP_SIZE=2g
EOF
chmod 600 .env
```

Generate and store credentials before the first start:

```bash
bash ./tools/utils/deployment/credentials-conf.sh
```

Download the certificate tool for the matching Wazuh release and generate certificates. Add every address that Wazuh agents use to reach this host with `--agent-san`:

```bash
docker network create thehive-wazuh  # only if the network does not already exist
curl -fsSLo ./wazuh-certs-tool.sh \
  https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-certs-tool-5.0.0.sh
sudo bash ./tools/utils/deployment/certificates-conf.sh \
  --cert --copy --priv --agent-san <WAZUH_MANAGER_ADDRESS>
```

Replace `<WAZUH_MANAGER_ADDRESS>` with the stable IP or DNS name configured on the agents. The generated CA, private keys, and credential files are local secrets and are excluded from Git.

## Migration safeguards

- The 4.x and 5.x Wazuh indexers use incompatible data formats. Preserve 4.x history with the documented snapshot/restore procedure; the old indexer volumes are not readable by 5.x.
- Export agent identities from the stopped 4.14 manager using the official `wazuh-migrate-identity.py` tool, then import and verify them on 5.0. The migration bundle contains agent keys and must be treated as a credential.
- Wazuh 5 replaces manager-side `<integration>` scripts with Dashboard Notifications channels and Alerting monitors. Recreate the TheHive channel and alert monitor after migration; the API key belongs in the channel's `Authorization: Bearer ...` header, not in Compose or manager configuration.
- Keep the 4.x stack and its volumes until agents, dashboard, historical alerts, and TheHive notifications are verified.

See the official [Wazuh Docker migration guide](https://documentation.wazuh.com/current/migration-guide/docker-kubernetes-deployments.html) and [Integratord-to-Notifications migration guide](https://documentation.wazuh.com/current/migration-guide/integratord-notifications.html) before cutover.
