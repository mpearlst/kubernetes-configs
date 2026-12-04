# Archive

Retired manifests kept for reference. Nothing here is deployed: the ArgoCD
ApplicationSet only watches `funland/*/*`, and Renovate ignores `archive/**`.

To bring an app back, move its directory back under `funland/<namespace>/<app>/`,
update image and chart versions (they have not been maintained here), and
re-create any 1Password items its `ExternalSecret`s expect.

Some apps also have pieces outside their own directory (for example a database
cluster under `archive/funland/cnpg/cnpg-clusters/`). Restore those too, and
check the app's `README.md` for any extra steps.
