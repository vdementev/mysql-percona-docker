# Support and lifecycle

**This image is deprecated.** It is replaced by
[`lotuswebagency/mysql-percona`](https://hub.docker.com/r/lotuswebagency/mysql-percona)
([source](https://github.com/LotusWebAgency/docker-images-mysql-percona)). The December
2026 build is the last one. Every tag below stays pullable, but none of them
gets another rebuild: no base-image patches, no package updates, no upstream
releases. Move to `lotuswebagency/mysql-percona:8.4`; `latest` there is 9.7, so pin the series. The
[migration notes](https://github.com/LotusWebAgency/docker-images-mysql-percona#from-dementevmysql-percona)
list what differs.

## Tags

| Tag | Contents |
|---|---|
| `latest` | The newest build of the current series. Frozen at the December 2026 build. |
| `8.4.13-13` | That exact Percona Server release. |
| `8.4` | The newest release of the 8.4 LTS series. |

Version tags are read out of the image after it is built and tested, so a tag
can never claim a server version the image does not actually run.

Architectures: `linux/amd64`, `linux/arm64`.

## What "supported" means

Nothing is supported here any more. The tags are kept pullable so existing deployments keep working, with the CVE and base-image state of the final build. Fixes, new upstream versions and support go to the successor.

## Upgrades

MySQL data directories upgrade in place and do not go back. Before moving to a
new server version:

1. Take a backup — XtraBackup is in the image, `tests.sh` exercises the full
   restore path.
2. Read the upstream release notes for the versions you are skipping.
3. Pull the new version tag explicitly rather than following `latest`.

Downgrading means restoring a backup taken on the old version.

## Pinning

For a database, pin the full version tag at minimum, and the digest if you want
byte-identical:

```yaml
services:
  mysql:
    image: dementev/mysql-percona:8.4.13-13@sha256:...
```

## Patch cadence

None. The December 2026 build is the last one, and the weekly rebuild is removed.

## Getting help

Support and issues go to the successor:
[github.com/LotusWebAgency/docker-images-mysql-percona/issues](https://github.com/LotusWebAgency/docker-images-mysql-percona/issues).
Security reports go through [SECURITY.md](SECURITY.md).
