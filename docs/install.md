# Install Xtream VOD Unified v0.6.2

[Home](../README.md) · [Use the addon](usage.md) · [Operations](operations.md)

## Before you start

You need Linux, Docker Compose, a trusted HTTPS hostname and host nginx with auth_request support, plus an authorized Xtream VOD provider. This source release requires a local Docker build; it does not ship a registry image. Use the Unified Dockerfile, not the old two-service setup.

If restoring an existing installation, use its own protected image/Compose/database backup instead of creating a new volume. The root compose.yaml is a historical HomeDocker reference. See [historical recovery reference](https://github.com/olivergiangvu/xtream-vod-bridge/blob/v0.6.0/docs/install.md).

## 1. Download and configure

```bash
git clone --branch v0.6.2 https://github.com/olivergiangvu/xtream-vod-bridge.git
cd xtream-vod-bridge
cp .env.example production.env
chmod 600 production.env
nano production.env
```

Replace placeholders with your own values:

| Setting | Purpose |
| --- | --- |
| PUBLIC_BASE_URL, ADMIN_PUBLIC_ORIGIN | Your externally reachable HTTPS origin, including nonstandard port if used |
| XTREAM_BASE_URL, XTREAM_USERNAME, XTREAM_PASSWORD | Authorized global provider; required by the current startup validator |
| ADDON_TOKEN, ADMIN_TOKEN, PLAYBACK_SECRET | Three independent random secrets, each at least 32 characters |
| SOURCE_SECRETS_KEY | Persistent Fernet key; store with the encrypted database backup |
| XTREAM_UNIFIED_MODE | 1 |
| LEGACY_SYNC_ENABLED | 1 for global provider sync; change only if you understand the behavior |

Use openssl rand -hex 32 three separate times. Generate the Fernet key with Python and cryptography as described in .env.example (or inside the built image). Never reuse secrets or put provider credentials in public URLs.

## 2. Build and start a new, independent installation

```bash
docker build -f Dockerfile.unified -t xtream-vod-unified:0.6.2 .
docker run --rm --entrypoint python xtream-vod-unified:0.6.2 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
```

The second command prints a new private key for a **new** installation only. Put it into SOURCE_SECRETS_KEY in production.env before starting. Never replace the key of an existing database.

Save the following as compose.install.yml in this checkout. It creates its own named volume; do not use it against an existing live volume.

```yaml
services:
  unified:
    image: xtream-vod-unified:0.6.2
    pull_policy: never
    restart: unless-stopped
    env_file: production.env
    ports:
      - "127.0.0.1:18769:8767"
    volumes:
      - vod_data:/data
    security_opt:
      - no-new-privileges:true
    cap_drop: [ALL]
    read_only: true
    tmpfs:
      - /tmp:rw,nosuid,nodev,noexec,size=16m
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8767/live',timeout=3)"]
      interval: 60s
      timeout: 5s
      retries: 3
      start_period: 20s
volumes:
  vod_data:
```

```bash
docker compose -f compose.install.yml config -q
docker compose -f compose.install.yml up -d
curl -fsS http://127.0.0.1:18769/live
curl -fsS http://127.0.0.1:18769/ready
docker compose -f compose.install.yml exec unified python -m admin_auth set-password
```

Choose a strong Owner password (14+ characters). This interactive command sets the initial Owner password; rerunning revokes browser sessions. If readiness fails, check service logs locally, volume permissions and required configuration. Do not publish the backend.

## 3. Configure protected HTTPS

The following is a **configuration example for a dedicated host nginx TLS server block**, adapted from the repository's unified routing design. Do not paste it into an existing unrelated vhost. Keep the backend loopback-only. Configure your own hostname/certificate and matching PUBLIC_BASE_URL/ADMIN_PUBLIC_ORIGIN. The same origin must be used for login and playback.

```nginx
# Inside your dedicated HTTPS server { } block:
location = /__xtream_admin_gate_check {
    internal;
    auth_basic off;
    auth_request off;
    proxy_pass http://127.0.0.1:18769/api/auth/gate-check;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header Cookie $http_cookie;
    proxy_set_header Authorization "";
    proxy_set_header X-Forwarded-Proto https;
    access_log off;
}
location @xtream_login {
    return 302 /admin-signin/;
}
location ^~ /admin-signin/ {
    auth_basic off;
    auth_request off;
    proxy_pass http://127.0.0.1:18769/gateway/;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For "";
    proxy_set_header Authorization "";
    client_max_body_size 4k;
    access_log off;
}
location ^~ /admin/ {
    auth_basic off;
    auth_request /__xtream_admin_gate_check;
    error_page 401 = @xtream_login;
    proxy_pass http://127.0.0.1:18769/;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For "";
    proxy_set_header Authorization "";
    access_log off;
}
location ^~ /a/ {
    proxy_pass http://127.0.0.1:18769;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto https;
    access_log off;
}
location ^~ /play/ {
    proxy_pass http://127.0.0.1:18769;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_buffering off;
    proxy_read_timeout 300s;
    access_log off;
}
location / { return 404; }
```

Validate nginx -t before reload. This example is not a tested turnkey WAN installer; review TLS, headers, login, Range streaming and access restrictions in your own environment before exposing it. Do not loosen the boundary if login fails.

From an unauthenticated browser, /admin/ and /admin/api/overview must redirect to sign-in, /admin-signin/ must show a login form, and /, /api/, /assets/, /gateway/, /console/ and the internal gate must not be public. Confirm a valid Owner login and logout. Test a private manifest and authorized playback. Keep a trusted network restriction until all checks pass.

## 4. Use the service

Open https://YOUR-HOST/admin/ (include your configured port). Sign in as owner, create a source and manifest using [the illustrated user guide](usage.md). Keep database and encryption key backups together. Do not enable automatic replacement of this local build.

For existing deployments, [operations](operations.md) describes maintenance and the historical recovery record. Never start a second writer against the same database.
