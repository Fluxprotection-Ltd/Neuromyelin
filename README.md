<p align="center">
  <a href="https://neuromyelin.com">
    <img src="assets/neuromyelin-logo.png" width="220" alt="NeuroMyelin" />
  </a>
</p>

<h1 align="center">NeuroMyelin Self-Hosted</h1>

<p align="center"><strong>Remember how you did things. Find what matters. Keep it on your server.</strong></p>

<p align="center">
  Your personal memory workspace for notes, files, useful answers and everyday routines.<br />
  Built and owned by <strong>FluxProtection Ltd</strong>.
</p>

<p align="center">
  <a href="https://neuromyelin.com">Website</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#choose-your-edition">Editions</a> ·
  <a href="CONFIGURATION.md">Configuration</a> ·
  <a href="https://neuromyelin.com/contact">Support</a>
</p>

---

## A place for the things you want to remember

A fix you worked out months ago. Notes for a holiday. A useful article you meant to read. A shopping list you use every week.

NeuroMyelin brings these together so you can save what matters, find it again and bring it back when you need it. Self-hosting puts your workspace on infrastructure you control, with the same installation serving your browser, desktop and phone.

| Save it | Find it | Bring it back |
| --- | --- | --- |
| Keep notes, files, lists, collections and Read Later items together. | Search your saved knowledge and use Recall to find previous answers. | Schedule Memory Actions to resurface saved items and support your routines. |

**Choose where it lives.** Run NeuroMyelin on your own Docker host, or use [NeuroMyelin Cloud](https://neuromyelin.com) if you prefer us to manage the hosting.

> **Self-hosted release:** one Docker container, with free Hobby and optional licensed features. Your data stays on your server.

## Get started

### What you need

- A working Docker installation with space for your files and database.
- A supported Linux **AMD64 or ARM64** container host, including Docker Desktop on Apple Silicon.
- For access from other devices: a trusted HTTPS address that those devices can reach.

The customer image includes the web app, API, scheduler, database, file storage, OCR and HTTPS proxy. You do not need to install Python, Node.js or PostgreSQL separately. Docker Compose is optional.

### 1. Start NeuroMyelin

**Optional: download the image first.** No GitHub login is needed. Docker selects the AMD64 or ARM64 version for your machine.

```sh
docker pull ghcr.io/fluxprotection-ltd/neuromyelin-selfhosted:1.2.0
```

Then start NeuroMyelin with the command below. You can also skip the pull step: `docker run` downloads the image automatically if it is not already installed.

```sh
docker run -d --name neuromyelin \
  --restart unless-stopped --stop-timeout 60 \
  -p 127.0.0.1:8787:8787 \
  -v neuromyelin_data:/data \
  ghcr.io/fluxprotection-ltd/neuromyelin-selfhosted:1.2.0
```

Docker downloads the public image automatically; no GitHub login is needed.
This starts **one container**. Keep the named volume: it stores your data and installation identity.
For Docker Compose, follow the configuration steps below.

#### Docker Compose setup

Download [compose.yml](compose.yml) and [.env.example](.env.example) into the same
directory, or use the copies in this checkout. From that directory, run:

```sh
cp -n .env.example .env
chmod 600 .env
```

Edit `.env` to set `SELFHOSTED_PUBLIC_URL` and, optionally, `NEUROMYELIN_IMAGE`.
Keep your existing `.env` when upgrading. Then start the service:

```sh
docker compose --env-file .env -f compose.yml up -d
docker compose --env-file .env -f compose.yml logs neuromyelin
```

The `.env` file is for operator configuration. Keep passwords and access keys in
private files under `secrets/`, mounted read-only using the examples in Compose.
Never paste them into `compose.yml`. See [configuration](CONFIGURATION.md).
The database password, encryption/signing keys and setup token are generated
automatically on first start and retained privately in the data volume; do not
create or replace them in `.env`. A default `docker run` installation needs no
environment file. The mobile app's `.env` is separate from this Docker setup.

For an existing installation, keep the same Compose project and data volume.
Do not switch an existing `docker run` deployment to Compose without explicitly
reusing its volume; otherwise it will appear as a new empty installation.

### 2. Create your account

Open **[localhost:8787](http://localhost:8787)** on the Docker computer, then display the setup code:

```sh
docker logs neuromyelin
```

Look for the prominently marked setup-code block. Enter the code in your browser and create the owner account. Keep the code private until setup is complete.

You can start with Hobby without a NeuroMyelin Cloud account, a licence or an email-delivery service. New Hobby installations include one user. A licence includes five users; add accounts under **Settings → Installation & licence**. Existing Hobby installations retain their previous allowance. Each user has their own private content.

### 3. Save something useful

Create a note, save a file or add an everyday list. Try searching for it, then create a Memory Action to bring it back at a time you choose.

For optional configuration, use the commented examples in [compose.yml](compose.yml) and the [configuration guide](CONFIGURATION.md).

## Use it across your devices

| Client | How to connect |
| --- | --- |
| **Web browser** | Open your installation’s address and sign in. |
| **macOS desktop** | Choose **Connect to a self-hosted server** and enter your server address. |
| **iPhone** | Choose **Connect to your own server**, enter its HTTPS address, and sign in with your local email and password. |

Online access is available to **both Hobby and licensed installations**. Your server decides which features and permissions each account has. Sign out from Profile before changing accounts or servers; sync pending offline edits first.

On the Docker computer, desktop access can use `http://localhost:8787`. On an iPhone, `localhost` means the phone itself—use your server’s reachable HTTPS address instead. Windows, Linux desktop and Android distribution are not included in this release.

### Access from outside the Docker computer

Point your domain at your server and allow inbound ports **80 and 443**. For a new installation, use this command instead of the local-only command above:

```sh
docker run -d --name neuromyelin \
  --restart unless-stopped --stop-timeout 60 \
  -p 80:80 -p 443:443 \
  -e SELFHOSTED_PUBLIC_URL=https://memory.example.com \
  -v neuromyelin_data:/data \
  neuromyelin-selfhosted:local
```

Replace `memory.example.com` with your domain. The included HTTPS proxy obtains and renews certificates; this requires working DNS and internet access. Keep port **8787** local.

If you already started the local container, stop and remove that container before recreating it with the same data volume. **Do not delete the volume or run two containers against it.** See [operations and backups](OPERATIONS.md) before changing an existing installation.

## Choose your edition

One Docker image serves both editions. Applying a licence unlocks the additional features in your existing installation—there is no separate download or data migration.

| | Hobby | Licensed |
| --- | --- | --- |
| **Price** | **Free** | **£8/month or £80/year per installation**¹ |
| Users included | 1 on new installations | 5, with additional seats available |
| Notes, files, search, lists and collections | Up to 100 memories | Unlimited |
| Imports | 1 a month, up to 25 notes | Unlimited |
| Browser, macOS desktop and iOS online access | Included | Included |
| Storage | Your available host storage | Your available host storage |
| Basic Memory Actions | 2 active actions per user | 50 active actions per user |
| Personal routine learning | Limited preview | Advanced learning and conditional actions |
| Connected email and calendar | Not included | Included with provider configuration and consent |
| Roles | Owner; existing household accounts preserved | Administrator, Member and Read only assignment |
| Owner administrative activity | Not viewable | Member creation, role changes and disabling performed by the owner |
| Hunter AI chat and mobile AI Talk | Not included | Your own provider or Ollama |
| People, vehicle and home pages | Not included | Included, and Ask answers from them and from your reminders |
| Phone alerts through the NeuroMyelin push relay | Not included | Included |
| Advanced search and knowledge tools | Not included | Fielded search, verified procedures, learned answers and consolidation |
| Desktop and iOS offline access | Not included | Included, subject to signed licence validity |
| Data export | Subject to account permissions | Subject to account permissions |

¹ **Licence pricing.** Additional users cost **£4/month or £40/year each**, matching your billing period. Monthly and yearly subscriptions unlock the same features. Hosting, storage and AI-provider costs are separate.

When purchasing becomes available, sign in or create a verified account at [My licences](https://app.neuromyelin.com/app/licences) to buy and manage your licence. No paid Cloud subscription is required. Your activation code is emailed to you and available in that account; your local self-hosted login remains separate. Enter the code under **Settings → Installation & licence**. Licensed installations check in daily; access is bounded by the signed licence and verification deadlines. If paid access expires, saved content and history remain, with Hobby limits and existing account permissions applying. A workspace over 100 memories keeps everything and can still read, export and delete, but cannot add more. Read [licensing, renewal and downgrade behaviour](OPERATIONS.md#upgrade-and-renewal).

## AI, storage and integrations

Start with the included local storage, then configure what you need:

- **Ollama:** use your own model server, or enable the optional Docker service. Available to both editions; model downloads and suitable compute are required.
- **External file storage:** optional SFTP or supported S3-compatible storage, with secret-file configuration.
- **Email delivery and proxies:** optional administrator settings for your environment.
- **Connected email and calendar:** licensed features requiring your own provider setup and user consent.

Examples are **commented out by default** in [compose.yml](compose.yml). Follow the [configuration guide](CONFIGURATION.md) for supported settings and limitations. NeuroMyelin Cloud AI credits are not included. Optional generic phone alerts require a configured relay and a compatible mobile app release.

## What to expect from notifications

Memory Actions run **on your server**, even when every app is closed. Results are saved in **Memory Actions → History** and become available when you reconnect.

**Optional phone alerts use the NeuroMyelin push relay and Apple/Google**, for licensed installations. The administrator must configure the relay origin supported by the mobile app release, then each user opts in under Memory Actions settings. Files, memories, emails and results remain on your server; the relay processes only device identifiers, opaque event IDs, generic alerts and delivery metadata. Opening an alert fetches its result directly from your server. No NeuroMyelin APNs/Firebase sending credentials are distributed. Previously scheduled local reminder alerts remain a separate feature. See [configuration](CONFIGURATION.md#optional-mobile-push-relay).

## Your data, your installation

Your memories, database and locally stored files live in the persistent `/data` volume. You manage the server, updates, storage and backups. Deleting that volume deletes the installation.

Optional AI, email and external storage integrations communicate with the providers you configure. Licence activation and renewal contact the licensing service, but do not upload your memories or files to it. Self-hosting does not make an external provider local.

- [Back up, restore and update safely](OPERATIONS.md#backup-restore-and-update)
- [Recover a local account password](OPERATIONS.md#password-recovery)
- [Configure secrets, storage, Ollama and proxies](CONFIGURATION.md)

## Help and ownership

Visit [neuromyelin.com/contact](https://neuromyelin.com/contact) for support. When reporting a problem, include your image version, host architecture and the relevant error message. Remove passwords, tokens, setup codes and personal content from anything you share publicly.

**NeuroMyelin is proprietary software, owned and operated by FluxProtection Ltd.** Hobby provides a free edition; it is not an open-source licence. Public documentation and Docker distribution do not change the application’s licensing terms.

<p align="center">
  <a href="https://neuromyelin.com">NeuroMyelin</a> ·
  <a href="https://neuromyelin.com/privacy">Privacy</a> ·
  <a href="https://neuromyelin.com/terms">Terms</a> ·
  <a href="https://neuromyelin.com/contact">Contact</a><br />
  <sub>© 2026 FluxProtection Ltd. All rights reserved.</sub>
</p>
