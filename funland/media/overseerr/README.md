# Seerr (formerly Overseerr)

This directory deploys [Seerr](https://github.com/seerr-team/seerr), a media request management UI for Radarr/Sonarr/Jellyfin.

## Helm Chart

Deployed by `application.yaml` using the official `seerr-chart` Helm chart from the OCI registry `ghcr.io/seerr-team/seerr` (see the [Seerr Kubernetes docs](https://docs.seerr.dev/getting-started/kubernetes/)). The chart runs Seerr as a single-replica StatefulSet. The image tag is not pinned: it follows the chart's `appVersion`, so Renovate chart bumps also bump Seerr.

Chart-managed resources are named `seerr` (Service `seerr:5055`, StatefulSet, ServiceAccount, HTTPRoute).

## Access / SSO

Exposed as **`request.batlab.io`** on both the internal and external gateways via the chart's `route.main` HTTPRoute. Unlike Prowlarr/Radarr/Sonarr, Seerr is **not** routed through the Authentik proxy outpost: it has its own built-in authentication (local accounts / Plex / Jellyfin sign-in).

## Dependencies

- **Storage:** Longhorn PVC `overseerr-config` (5Gi) for `/app/config`. It is defined in `pvc.yaml`, outside the Helm release, and passed to the chart with `config.persistence.existingClaim`. It carries `Prune=false,Delete=false` so Argo CD never removes it.

## Manual setup (no declarative equivalent)

In Seerr's setup wizard, connect it to Radarr and Sonarr using their API keys and in-cluster URLs (`http://radarr.media.svc.cluster.local:7878`, `http://sonarr.media.svc.cluster.local:8989`), and configure its own local authentication.
