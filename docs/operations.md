# Operations — Xtream VOD Unified

[Home](../README.md) · [Install](install.md) · [User guide](usage.md)

## Check the running service

From your existing Compose directory, use the same project name and file(s) that started the service. For the new-install example:

```bash
docker compose -f compose.install.yml ps
curl -fsS http://127.0.0.1:18769/live
curl -fsS http://127.0.0.1:18769/ready
docker compose -f compose.install.yml logs --tail=80 unified
```

Liveness checks the process; readiness checks SQLite. Redact all provider credentials, manifest and signed playback URLs from reports. Keep access logging off for token-bearing paths.

## Backup and recovery

Back up a consistent SQLite snapshot (including all application data), matching SOURCE_SECRETS_KEY, the complete private production.env, Compose, nginx configuration and the exact local image/verified image archive. Use an online SQLite backup or a controlled stop for consistent storage. An image backup alone cannot restore user accounts or encrypted source credentials.

Restore the matching image, key and data without starting a second writer. Never restore an older checkpoint without considering newer data loss. The [historical HomeDocker DR record](deployment/homedocker-v0.6.md) is an example of one operator's recovery plan, not your instance's configuration.

## Upgrade a local source build

1. Review the new stable release and keep the current image and backup.
2. Build the target tag with Dockerfile.unified, not the legacy Dockerfile.
3. Validate the new build in a separate test environment with independent storage and port. Check login, frontend readability, manifest and authorized Movie/Series Range playback.
4. Update the image selector in the **existing** Compose project only; do not replace its private environment, volume or nginx routes.
5. Recreate the existing unified service and verify health, readiness and playback. Roll back to the retained image if necessary.

The current release is [v0.6.2](https://github.com/olivergiangvu/xtream-vod-bridge/releases/tag/v0.6.2), source-only. A local Docker tag is not a registry distribution; automatic registry update tools do not discover new source builds.

## Optional Docker dashboard

A management dashboard can adopt an existing Compose project without redeploying it. Confirm the canonical Compose path and permissions first. Do not generate a duplicate stack or grant broad read access to secret files. Docker socket access is privileged. One-click redeploy requires a separate backup and compatibility check.

## Troubleshooting

See [User guide](usage.md) for playback/source problems and [Security](../SECURITY.md) for private reporting. Do not expose the raw backend or bypass nginx session checks to fix login. Historical v0.6.0 restore and Dockhand instructions remain in the [v0.6.0 documentation](https://github.com/olivergiangvu/xtream-vod-bridge/blob/v0.6.0/docs/operations.md).
