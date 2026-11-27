# Operating your NeuroMyelin installation

[Back to the overview](README.md) · [Server configuration](CONFIGURATION.md)

The commands below use the current public release. For an existing installation, use its installed version when backing up or restoring.

## Upgrade and renewal


One image serves both editions. A paid user buys monthly or yearly, obtains an
activation code and enters it under **Installation & licence**. The server binds
the activation to its persistent installation ID and verifies the signed
entitlements locally. All clients use those backend entitlements.

The local server refreshes once daily. Signed validity extends through the paid
period, with at most seven additional days of payment grace. Newly issued
licences also need verification at least every seven days; the installation
checks daily and provides a Check licence now button. A signed revocation takes
effect on check-in. An issuer outage preserves access until the earlier signed
verification/grace deadline. When that deadline passes, paid work pauses and Hobby limits
apply. Data, history and export remain; existing restrictive roles do not become
more permissive. New installations have a one-user Hobby allowance; older installations retain five. Existing accounts remain accessible after downgrade. The owner can disable accounts to regain the applicable allowance without deleting content.

Existing action downgrade handling retains definitions and asks which eligible
actions to keep active. Connected actions pause when connector eligibility is
lost. Upgrading restores eligibility; it does not silently approve edited or
previously paused automation.

Only installation/licence identifiers and activation/refresh credentials are
sent to the licence service. That service never receives memories or files.
Purchase and payment details are handled separately by the billing service.
Fully air-gapped paid deployments need a separately issued, bounded signed
licence; automatic subscription refresh cannot work without connectivity.

The customer image contains a verification public key only. The private signing
key belongs solely to the vendor licence service. A person controlling their
own server can modify the application; this mechanism enforces normal product
licensing, not tamper-proof DRM against the machine owner.

## Password recovery

The Docker host administrator can reset a local account without SMTP:

```sh
docker exec -it neuromyelin python -m selfhosted_runtime.recover
```

Enter the email and new password at the prompts. Passwords are not command-line
arguments. Recovery revokes existing sessions. Normal password changes are
available in installation settings and revoke other sessions.

## Backup, restore and update

Use a cold backup to keep PostgreSQL, files and encryption keys consistent:

```sh
docker stop neuromyelin
docker run --rm --volumes-from neuromyelin \
  --entrypoint tar ghcr.io/fluxprotection-ltd/neuromyelin-selfhosted:1.2.2 \
  -czf - -C /data . > neuromyelin-backup.tar.gz
docker start neuromyelin
```

Keep this archive private: it contains account data, encryption material and
licence refresh credentials. Store an encrypted off-host copy. Test restores.

Restore into a **new, empty** volume, then start one container using that volume:

```sh
docker run --rm -i -v neuromyelin_restored:/data \
  --entrypoint tar ghcr.io/fluxprotection-ltd/neuromyelin-selfhosted:1.2.2 \
  -xzf - -C /data . < neuromyelin-backup.tar.gz
```

For upgrades, take a backup, pull the new version, stop/remove the old container,
then repeat its `docker run` command with the new image and **same volume and
public URL**. Migrations run before the API starts, with a separate database
administrator connection. The running API uses a non-superuser role without
row-security bypass. Do not downgrade an image against a migrated database;
restore the matching backup into another volume instead.

## Activate a manually issued licence

If NeuroMyelin support has issued you a licence, use the activation code under
**Settings → Installation & licence**, then select **Check licence now**.
An activation code and a signed-licence file are different formats; use the
matching field. Never share activation codes or licence files in public issues.

## Customer licence account

The verified customer account at https://app.neuromyelin.com/app/licences provides activation codes, email resend, licence status and Stripe invoices/cancellation. It is separate from your self-hosted account and does not require a paid Cloud plan. Keep access to the verified purchase email. Historical and manually issued licences appear when the matching verified email first opens My licences.

Confirmed payment queues an activation email. Renewals update the existing licence and queue a confirmation; an activated server refreshes automatically. If mail delivery is delayed, use the account page. Only replace an activation code when necessary: replacing it stops the old credential from refreshing, so enter the new code on your installation.
