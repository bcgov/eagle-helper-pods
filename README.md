# eagle-helper-pods

`eagle-helper-pods` is read-only, and its live parts have moved to other repositories.

## Where things moved

| Path | New home |
|---|---|
| `helm/clamav` | https://github.com/bcgov/eagle-api/tree/develop/helm/clamav |
| `openshift/secret-sync` | https://github.com/digitalspace/eagle-demi/tree/main/openshift/secret-sync |
| `openshift/templates/network-security-policies` | https://github.com/bcgov/eagle-api/tree/develop/openshift/templates/network-security-policies |
| `openshift/templates/certbot` | not moved, nothing certbot runs (measured 2026-12-08) |

## Metabase image build

`docker-images/metabase` is the build source of BuildConfig `metabase-epic` in `6cdc9e-tools`. The Helm chart is in git history at `d2b6187^:helm/metabase`. To change the image, unarchive this repo or move the folder and repoint the BuildConfig.

The Metabase Helm releases were uninstalled in dev, test and prod, so no Metabase workload runs in any of them (measured 2026-12-08). The Dockerfile content last changed on `2026-01-12` (commit 2ae1efe), and the newest build of `metabase-epic` completed the same day, after that change (measured 2026-12-08). No build has run since the file was restored.

## Older tooling

These parts have no live objects in dev, test or prod (measured 2026-10-20).

| Path | Purpose |
|---|---|
| `.jenkins` | BCDK build and deploy of `jenkins-epic`. |
| `openshift/jenkins` | Jenkins setup script and templates. |
| `openshift/setup-teardown` | Scripts that set up and tear down a full EPIC environment. |
| `openshift/templates/db-backup` | Database backup templates. |

## Related projects

The other EPIC repositories are listed under Repositories on the home page of the [docs site](https://docs-prod-fghdb3gjf6cehmdk.a01.azurefd.net) (IDIR sign-in required).
