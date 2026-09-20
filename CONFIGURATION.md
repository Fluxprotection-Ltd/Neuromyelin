# Self-hosted server configuration

Use [compose.yml](compose.yml). It starts only NeuroMyelin by default. Optional
Ollama, SFTP, HTTPS S3-compatible storage, SMTP and HTTP proxy settings are
commented out. Uncomment only the blocks you need, then run:

```sh
docker compose -f compose.yml up -d
```

Keep the same Compose project name and data volume when upgrading. Moving an
existing `docker run` installation to Compose requires pointing the data volume
at that existing volume; otherwise Compose creates a new empty installation.
Never run two containers against the same data volume.

## Secrets and environment files

For sensitive values, prefer the documented read-only file mounts. Supported
secret-file variables are `SMTP_PASSWORD_FILE`, `SFTP_PASSWORD_FILE`,
`MINIO_SECRET_KEY_FILE`, `R2_SECRET_ACCESS_KEY_FILE`, `HTTP_PROXY_FILE` and
`HTTPS_PROXY_FILE`. Set either the plain variable or its `_FILE` variant, not
both. A missing/empty file stops startup. Files are read during startup, so
recreate the container after rotation. Do not commit the `secrets/` directory.

The root bootstrap reads host-mounted secret files and writes a private runtime
environment under `/data/state`, readable by the application account. These
secrets are not written into per-user database settings or returned by settings
APIs. Docker administrators can still access them. Protect the data volume and
backups; secret files are not protection against a compromised Docker host.

For `docker run`, an environment file must be passed explicitly using
`--env-file /absolute/path/selfhosted.env`. Compose `.env` performs substitution;
a variable also needs an entry in `environment` or an `env_file` declaration to
reach the container. The commented example blocks use explicit environment keys.

## Ollama

Set both `SELFHOSTED_OLLAMA_URL` and `SELFHOSTED_OLLAMA_MODEL`. You can use an
existing Ollama server or uncomment the optional `ollama` service and its data
volume. For the latter, after starting Compose, download the selected model:

```sh
docker compose -f compose.yml exec ollama ollama pull llama3.2:1b
```

This uses only Docker commands and stores the model in `ollama_data`; no host
Python or Node installation is needed. Model downloads require disk space and
internet access. The example uses CPU inference; speed depends on your hardware.
See the [official Ollama Docker instructions](https://github.com/ollama/ollama/blob/main/docs/docker.mdx)
for supported acceleration configurations.

New users use this provider by default when configured. Existing users can
select **Settings → Account → AI provider → Ollama (your server)**, choose an
installed model, test and save. Explicit per-user disabled/alternative provider
preferences remain respected. It works with Hobby and licensed installations.
The configured endpoint is enforced on the backend for Ollama settings, tests
and execution; the user cannot replace it with a different internal address.

`localhost` means the NeuroMyelin container. For an Ollama installation on the
Docker host, use `host.docker.internal` and the commented `extra_hosts` entry.
For another host, configure its reachable address and restrict access to your
trusted network. Ollama access is not published by the example Compose service.

## External files

Choose one `STORAGE_BACKEND`: default `local`, `sftp`, `s3`/`minio`, or `r2`.
All users' uploads use this operator-controlled destination; the normal account
and tenant access checks still apply to downloads. Remote credentials stay on
the server. User settings cannot override the destination or test arbitrary
storage hosts. External storage does not move the database or notes stored in
it; PostgreSQL remains in the persistent local `/data` volume.

For SFTP, create a dedicated account and writable upload directory, then enable
the SFTP variables and both file mounts. The known-hosts file must contain the
server's verified OpenSSH host key (use `[hostname]:port` for a non-default port).
Obtain/confirm it with the server administrator through a trusted channel;
blindly accepting a scanned key does not establish trust. Unknown and changed
keys are rejected. Password authentication is currently supported. SSH key
authentication and SSH jump proxies are not included.

SFTP creates tenant/date subdirectories automatically. HTTPS S3-compatible
storage uses the `MINIO_*` options shown in Compose; use a dedicated bucket and
account. Cloudflare R2 can instead use `STORAGE_BACKEND=r2`, `R2_ENDPOINT`,
`R2_BUCKET`, `R2_ACCESS_KEY_ID`, and `R2_SECRET_ACCESS_KEY_FILE`. Certificate
verification remains enabled. HTTP object storage is not accepted by this
self-hosted configuration.

Changing from local to remote affects new uploads; existing local files remain
readable. After the first successful remote upload, the external destination is recorded under
`/data/state/storage-profile.json`. Startup rejects changes to its backend,
host/bucket/path (and SFTP user/port), including reverting to local, to prevent
silently losing access to remote files. Credentials can rotate without changing
that identity. There is no automatic remote-storage migration tool: back up,
migrate and verify objects before deliberately updating that recorded profile.

For another local disk, mount it at `/data/uploads`. For SMB, mount the share on
the Docker host and present it there using the commented uploads mount. This is
host-managed filesystem storage, not a native SMB client; the mount must support
the container's file ownership and permissions (application UID 10001). Copy
existing uploads first. Do not put PostgreSQL on an SMB share.

## Proxy

`HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY` configure outbound HTTP traffic.
Ollama/AI HTTP requests, the HTTPX licence/connector clients and S3-compatible
storage use these settings. Use `_FILE` variants for proxy URLs containing
credentials, with a corresponding read-only mount. Include localhost and your
internal Ollama/storage hosts in `NO_PROXY` if they should connect directly.
Localhost/internal defaults are provided when `NO_PROXY` is absent.

The proxy does not tunnel SFTP/SSH, SMTP or PostgreSQL. Private certificate
authorities and TLS-intercepting proxies need a separately trusted CA; TLS
verification is not disabled. The local tests exercise an HTTP proxy and bypass
behaviour, not every third-party proxy or provider configuration.

Inbound HTTPS is separate: bundled Caddy uses `SELFHOSTED_PUBLIC_URL` as
explained in the main README. Another reverse proxy needs deliberate HTTPS and
forwarded-header trust configuration.

## SMTP and account security

The optional SMTP block supports authenticated STARTTLS on port 587. For
implicit TLS (commonly port 465), set `SMTP_SSL=true` and `SMTP_TLS=false`.
Use your relay's actual values. SMTP alone does not enable verified email
changes; that account workflow remains unavailable in this preview. Host-admin
password recovery is documented in the main README.

## Ownership and licence display

Hobby users see a prominent **Unlicensed · Hobby edition** banner. Hobby remains a
valid free mode; the banner does not obstruct use. A server-verified active or
grace-period subscription removes it. Invalid/expired licences return to Hobby.
The server enforces feature entitlements independently of this UI banner.

Original NeuroMyelin code carries FluxProtection's ownership notice. See
[OWNERSHIP.md](OWNERSHIP.md). This does not override third-party
licences, and no notice can force an external AI tool or a Docker administrator
to retain controls in a modified copy. Subscription signing keys stay outside
customer images; image/source access does not provide those keys.
