# Self-hosted server configuration

## Create your local configuration

Place [compose.yml](compose.yml) and [.env.example](.env.example) together. From
that directory, create your local configuration without replacing an existing one:

```sh
cp -n .env.example .env
chmod 600 .env
```

Edit `.env` for your public URL and optional settings, then run:

```sh
docker compose --env-file .env -f compose.yml up -d
```

No passwords or private keys belong in Compose or the supplied `.env` template.
Put integration credentials in private files under `secrets/` and enable their
documented read-only mounts. The container generates its database password,
API key, encryption key, offline signing key and setup token on first start and
retains them in `/data/state`. Back up that volume; never regenerate those values
as part of an update. The mobile build's API `.env` setting is unrelated.

Only variables explicitly referenced in Compose reach the container. Public URL,
image and relay URL work directly from `.env`; optional integration blocks must
also be uncommented. After editing `.env` or rotating secret files, recreate the
service with `docker compose --env-file .env -f compose.yml up -d --force-recreate`.
Keep the same Compose project and data volume when upgrading.

## Optional mobile push relay

With a compatible mobile app and server release (database migration 068 or later),
set `SELFHOSTED_PUSH_RELAY_URL` to the HTTPS relay origin supplied for that release.
Leave it unset to disable relay delivery. The mobile app must be built for the
same relay origin; arbitrary third-party relay addresses are not accepted by the
published app. Restart the container after changing this setting.

Each user then opts in under **Memory Actions → Settings → Enable phone alerts**
in the native mobile app. Keep the app open while it receives the verification
notification. This needs a licence; Hobby installations do not use the relay. No Apple or
Firebase private sending keys belong in your server or mobile app.

The relay and Apple/Google process device identifiers, opaque event IDs, fixed
generic notification text, and delivery metadata. Files, memories, emails and
results stay on your server. Opening an alert retrieves its content directly
from your server; the phone must be able to reach it. Existing cloud integrations
you separately enable retain their own data flows.

Use **Disable phone alerts** to opt out. Sign-out also attempts revocation;
offline revocation is retried when the app reconnects, so generic alerts can
arrive until revocation completes or the pairing expires (at most thirty days
without renewal). A delivery already accepted by Apple/Google may still arrive.
Local scheduled reminder alerts remain independent. General notification inbox
items are not yet delivered through this Memory Action transport.

The relay is off by default. Use only the origin published with a released,
deployed relay and compatible mobile app; this documentation alone does not
make the service available on older releases.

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

For sensitive values, use the documented read-only file mounts. Supported
secret-file variables are `SMTP_PASSWORD_FILE`, `SFTP_PASSWORD_FILE`,
`MINIO_ACCESS_KEY_FILE`, `MINIO_SECRET_KEY_FILE`, `R2_ACCESS_KEY_ID_FILE`,
`R2_SECRET_ACCESS_KEY_FILE`, `HTTP_PROXY_FILE` and
`HTTPS_PROXY_FILE`. Set either the plain variable or its `_FILE` variant, not
both. A missing/empty file stops startup. Files are read during startup, so
recreate the container after rotation. Do not commit the `secrets/` directory.

Create the directory with `mkdir -p secrets` and `chmod 700 secrets`. Use a local
editor or your secret manager to write each required value into its named file;
set each file to mode `600`. Do not put credentials into shell commands/history.
For S3 the files are `secrets/s3_access_key` and `secrets/s3_secret_key`; for SMTP,
`secrets/smtp_password`. Uncomment their matching read-only mounts and `_FILE`
environment keys in Compose. An ordinary `.env` file is not a secret vault, and
interpolated secrets would be visible in `docker compose config` and Docker's
container environment. This template passes file paths instead of secret values.

Access-key-ID file support (`MINIO_ACCESS_KEY_FILE` / `R2_ACCESS_KEY_ID_FILE`)
requires a server image containing the updated secret-file loader; documentation
changes alone do not add this support to an older installed image.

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
preferences remain respected. Hunter chat and AI Talk need a licence.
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
