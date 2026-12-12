# Cloud Native PostgreSQL Clusters

This directory contains the definitions for various PostgreSQL clusters managed by the [Cloud Native PostgreSQL Operator](https://cloudnative-pg.io/). Each cluster is typically dedicated to a specific application.

## Defined Clusters

- `authentik-cnpg-cluster.yaml`: PostgreSQL cluster for Authentik.
- `vaultwarden-cnpg-cluster.yaml`: PostgreSQL cluster for Vaultwarden.
- `immich-cnpg-cluster.yaml`: PostgreSQL (VectorChord) cluster for Immich. Bootstraps by recovering from the B2 backups; archives under server name `immich-dbc-restored`.

## Scheduled Backups

The `scheduled-backups.yaml` file defines scheduled backup configurations for these PostgreSQL clusters.
