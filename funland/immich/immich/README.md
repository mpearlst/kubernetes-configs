# Immich

This directory contains the manifests for deploying [Immich](https://immich.app/), a self-hosted photo and video backup solution.

## Helm Chart

This deployment uses the `immich` Helm chart from the OCI registry `oci://ghcr.io/immich-app/immich-charts/immich` (see the [chart README](https://github.com/immich-app/immich-charts/blob/main/README.md)). The old HTTP repository has been removed.

`skipSchemaValidation: true` is set because the chart's values schema references a remote URL, which Helm 4 refuses to load.

## Dependencies

This application has the following dependencies:

- **[External Secrets](https://external-secrets.io/):** It uses External Secrets to fetch database credentials from 1Password.
- **PostgreSQL:** It requires a PostgreSQL database. This deployment uses a database managed by the [Cloud Native PostgreSQL (CNPG) operator](https://cloudnative-pg.io/).
- **Valkey:** It uses a Valkey instance for caching, which is deployed as part of the Helm chart.
- **NFS:** It requires a PersistentVolume for storing the photo and video library. This deployment uses an NFS-backed PersistentVolume.

## NFS library

The library is the NFS export `192.168.11.13:/mnt/tank/immich`, defined as the `immich-library-nfs` PersistentVolume in `application.yaml` and mounted at `/data` in the server pod.

### Permissions

The server runs as user and group `568` (set in `application.yaml`). The export directory should be owned by `568:568` with mode `770`. If the server cannot read or write it, it fails with `EACCES`.

### Startup folder checks

Once Immich has been initialized, the database records that these folders each contain a `.immich` marker file, and the server checks for them on every start:

`backups/`, `encoded-video/`, `library/`, `profile/`, `thumbs/`, `upload/`

A missing marker (`ENOENT`) usually means the export is empty or the wrong path is mounted. Immich creates the markers itself on a first start with an empty database. If you restore the database, **restore the library files to the export as well**, because the database backup does not contain them.

Do not create the markers by hand to get past the check unless you have confirmed the files are present, or accept that they are gone. See [Immich's folder checks](https://docs.immich.app/administration/system-integrity#folder-checks).

## Single sign-on

Sign-in goes through Authentik (`auth.batlab.io`). The provider, application and `immich-users` group come from the blueprint in `funland/authentik/authentik/immich-sso.yaml`. Only members of `immich-users` can sign in, and Immich creates their account on first login. An existing Immich account is linked when the email addresses match. Password login stays enabled.

Immich reads its settings from the `immich-config` secret (`IMMICH_CONFIG_FILE`), so **the admin settings in the web UI are read-only**. Change them in `application.yaml` and restart the server.

Both Immich and Authentik read a 1Password item named `immich-sso`:

- `immich_client_id`
- `immich_client_secret`

## Secrets

This application requires a secret named `immich-secret` with the following keys:

- `DB_URL`
- `DB_HOSTNAME`
- `DB_PORT`
- `DB_USERNAME`
- `DB_PASSWORD`
- `DB_DATABASE_NAME`

External Secrets creates it from `immich-dbc-app`, the secret CloudNativePG generates in the `postgres` namespace. The `immich-db` SecretStore reads it with the `immich-db-reader` service account, which may `get` that one secret only. The `username` and `password` keys fill the values above.

The server reads these as environment variables, so restart it after the password changes (for example after the database is rebuilt):

```sh
kubectl rollout restart deployment/immich-application-server -n immich
```

The CNPG manifest still pushes a copy of the credentials to the 1Password item `immich-db-credentials`; Immich no longer reads it.
