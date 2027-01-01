# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [2.0.10] - 2027-01-01

### Changed

- **`rocketchat/rocket.chat:9.1.2` moved to `rocketchat/rocket.chat:9.1.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.9] - 2026-12-23

### Changed

- **`rocketchat/rocket.chat:9.1.1` moved to `rocketchat/rocket.chat:9.1.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.8] - 2026-12-20

### Changed

- **`rocketchat/rocket.chat:9.0.1` moved to `rocketchat/rocket.chat:9.1.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.7] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.6] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mongo:8.0` was rebuilt upstream**; the pin moved from `sha256:c64925bc6136…` to `sha256:409c6c0c6251…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.5] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-12-09

### Security

- **`mongo:8.0` was rebuilt upstream**; the pin moved from `sha256:9441accde1ef…` to `sha256:c64925bc6136…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337).

## [2.0.2] - 2026-12-05

### Security

- **`mongo:8.0` was rebuilt upstream**; the pin moved from `sha256:479e85ced54f…` to `sha256:9441accde1ef…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **`rocketchat/rocket.chat:9.0.0` moved to `rocketchat/rocket.chat:9.0.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [2.0.1] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.0] - 2026-11-22

### Before upgrading

- **LDAP, SAML and Custom OAuth logins stop working without a Premium licence.** That is the one disruption of this major, and `update.sh` will not cross it on its own: run `./update.sh --allow-major` after reading this. Make sure at least one administrator signs in with a local username and password first (the account the setup wizard creates does). Rocket.Chat 9.0 also removes the built-in Drupal, Facebook, GitHub Enterprise, LinkedIn, Meteor, Twitter, WordPress and Dolphin OAuth logins and Atlassian Crowd; their users keep their accounts and need another way in. Rocket.Chat's guide: [Prepare for Authentication Changes in 9.0.0](https://docs.rocket.chat/docs/prepare-for-authentication-changes-in-9-0-0).
- **Back up first; going back is a restore, not a checkout.** 9.0's migrations are one-way. Measured from 8.9.1 there are 18 of them: settings removed, the anonymous role removed and its holders deactivated, `phone` → `phones`, `freeSwitchExtension` → `sipExtension`, unused indexes dropped. The README's Updating section has the one-line dump and the restore that goes back to v1.10.x. MongoDB does not change: still 8.0 on featureCompatibilityVersion 7.0.
- **Integrations and custom scripts.** Webhook scripts run without Babel, in strict mode (implicit globals, `this` in plain functions, `arguments.callee`, octal literals). The `Custom_Script_On_Logout`, `_Logged_Out` and `_Logged_In` settings no longer get Meteor in the page. REST answers 401 without a session and 403 for a refused request, where it often answered 400. 157 deprecated DDP methods, the `query` and `fields` parameters and `/ufs` are gone, and `POST /v1/push.token` answers with flat fields.

### Changed

- **Rocket.Chat 8.9.1 → 9.0.0** (`rocketchat/rocket.chat:9.0.0`, a template major). Read by hand: the [9.0.0 release notes](https://github.com/RocketChat/Rocket.Chat/releases/tag/9.0.0). Engine list: Node 24, MongoDB 8.0, which this stack already runs since v1.10.0. Beyond the changes above:
  - Security fixes that 8.9.1 does not have: SSRF checks for Livechat triggers, NoSQL injection, message and UiKit validation, federation checks, role permissions, 2FA email limits. The image moves to Node.js 24.22.1 on Debian bookworm, which fixes a Brotli decoder out-of-bounds write (CVE-2026-111497).
  - New: LiveKit video calls, a native XMPP server for federation, workspace-wide ABAC, a redesigned user card. New workspaces start with Omnichannel off; existing ones keep their setting.
  - WebDAV, Gravatar, legacy federation and the Matrix bridge, and legacy GCM push are removed.
- **`MESSAGE_MAX_PARSE_LENGTH` is set from `ROCKETCHAT_MESSAGE_MAX_PARSE_LENGTH`, default 10000**, Rocket.Chat 9.0's new default. Before 9.0 there was no limit. Longer messages render as plain text, not markdown. Workspaces on the default maximum message size (5000) never see it. `0` in `.env` brings back the old behaviour, which the compose file's fixed environment block left no way to do.

### Added

- **CI signs in as an administrator made before the upgrade.** The upgrade drill registers the first account on the previous release, which Rocket.Chat makes an administrator with a local password. After the upgrade, that account must sign in through the REST API and still hold the admin role (`tests/e2e-admin-survives.sh`; no password reaches a command line or the log). Measured locally from 8.9.1 to 9.0.0 on the same database: migrations 336 to 353 ran, the account signed in on 9.0 with roles `user admin`, and `/api/v1/me` without a session answered 401.

## [1.10.1] - 2026-11-21

### Security

- **`mongo:8.0` was rebuilt upstream**; the pin moved from `sha256:d97fea17ccb8…` to `sha256:479e85ced54f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.0] - 2026-11-16

### Changed

- **MongoDB 7.0 moved to 8.0** (`mongo:8.0`, 8.0.38), for the database and for the backups container that dumps it. Rocket.Chat 8.x documents MongoDB 8.0 or later as its requirement, the 8.9.1 and 9.0.0 notes list `MongoDB: 8.0` under engine versions, and on 7.0 every start logs that support for it is going away. The 7.0 line was kept while MongoDB 8 refused Ubuntu's own 7.0 kernels; 8.0.37 recognises the ones that carry the fix ([SERVER-131779](https://jira.mongodb.org/browse/SERVER-131779)). The data keeps featureCompatibilityVersion 7.0: MongoDB 8.0 runs on it and 7.0 still opens it, so going back is a checkout. A later release raises it to 8.0.

### Added

- **CI proves the way back.** Whenever this release and the previous one run different MongoDB lines, the deployment verification ends by starting the previous release's mongod on the data the new one ran on, and requires it to open the database. For this release ([run 43894791080](https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/actions/runs/43894791080)), v1.9.1 came up first on MongoDB 7.0. This release then started on the same volumes as an upgrade to 8.0.38 with featureCompatibilityVersion 7.0, on kernel 7.0.0-1019-azure. The backup and restore tests passed on 8.0, and MongoDB 7.0.48 from v1.9.1 opened the data again: 86 collections in `rocketchat`.

### Before upgrading from MongoDB 7.0

- **Check the kernel.** MongoDB 8 stops at startup on Linux kernels 6.19.0 through 7.0.13 ([SERVER-121912](https://jira.mongodb.org/browse/SERVER-121912)), Docker Desktop's 7.0.12 among them; 7.0.14 and later are fine, and so are Ubuntu's own 7.0 kernels that carry the fix. `docker run --rm --entrypoint mongod mongo:8.0 --version` prints `db version v8.0.38` on a kernel it accepts and the reason on one it refuses. On such a host, set `ROCKETCHAT_MONGODB_IMAGE_VERSION=7.0` in `.env` before updating. `./update.sh` from v1.9.0 on runs this check itself and stops.
- **Have a backup from today.** `./update.sh` from v1.9.0 on writes one. Updating with `git pull` instead, write it yourself: `docker compose -p rocketchat exec backups bash -c 'mongodump -h mongodb:27017 --db rocketchat --gzip --archive="$DATA_BACKUPS_PATH/$DATA_BACKUP_NAME-$(date +%Y-%m-%d_%H-%M)-before-mongodb-8.0.archive.gz"'`. The scheduled pruning removes it after `DATA_BACKUP_PRUNE_DAYS` (7 by default); copy it off the host to keep it longer. `./rocketchat-restore-database.sh` lists and restores it.
- **featureCompatibilityVersion must be 7.0.** `./update.sh` from v1.9.0 on raises it. With `git pull`, check it while 7.0 still runs: `docker compose -p rocketchat exec mongodb mongosh --quiet --eval 'db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})'`. If it says 6.0, raise it first: `docker compose -p rocketchat exec mongodb mongosh --quiet --eval 'db.adminCommand({setFeatureCompatibilityVersion: "7.0", confirm: true})'`.
- **Going back.** Until a later release raises featureCompatibilityVersion to 8.0, checking out the release you came from and running `docker compose -f rocketchat-traefik-letsencrypt-docker-compose.yml -p rocketchat up -d` brings 7.0 back on the same data, with no restore.

## [1.9.1] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.0] - 2026-11-13

### Added

- **`update.sh` checks a MongoDB line move before it makes one.** When the release it moves to runs MongoDB on its next line, it runs the new mongod once on this host and stops if the kernel refuses it (MongoDB 8 does not start on Linux kernels 6.19.0 through 7.0.13), raises the data's featureCompatibilityVersion to the running line if it is lower (data a 6.0 server wrote keeps 6.0 under 7.0, and 8.0 will not open it), and writes a backup named `<name>-<stamp>-before-mongodb-<line>.archive.gz` next to the scheduled ones. After `docker compose up -d` it waits for MongoDB to report healthy, or prints the checkout that goes back. The next release moves MongoDB from 7.0 to 8.0, and `update.sh` runs from the release you are on: updating to this one first is what puts these checks in front of that move.

## [1.8.18] - 2026-11-13

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:6c126fa33b12…` to `sha256:9896df581dfd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.17] - 2026-11-13

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:8bb4442761a6…` to `sha256:6c126fa33b12…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.16] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.8.15] - 2026-11-06

### Changed

- **`rocketchat/rocket.chat:8.9.0` moved to `rocketchat/rocket.chat:8.9.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.13] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.12] - 2026-10-28

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:ff35930c973a…` to `sha256:8bb4442761a6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:c53852c00c23…` to `sha256:ff35930c973a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-17

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:9650758f83af…` to `sha256:c53852c00c23…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.6] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-14

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:1f995ad6fdb9…` to `sha256:9650758f83af…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.8.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-10-06

### Changed

- **`rocketchat/rocket.chat:8.8.1` moved to `rocketchat/rocket.chat:8.9.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
  MongoDB stays on 7.0. The 8.9.0 notes list `MongoDB: 8.0` under engine versions, as the 8.8.1 notes did, and the startup check is
  byte-for-byte the one 8.8.1 runs: it exits only below 7.0 and logs a deprecation for 7.x, because 9.0.0 drops it. MongoDB 8.0 is
  still not a drop-in: it exits at startup on kernels 6.19 and later unless the kernel is 7.0.14 or newer, and it recognises Ubuntu's
  own 7.0 kernels only from 8.0.35, while the newest `mongo:8.0` image is 8.0.32. That move belongs with Rocket.Chat 9.0.0.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.1] - 2026-10-02

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:9854f7139445…` to `sha256:1f995ad6fdb9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.7.7] - 2026-09-23

### Fixed

- **A restore left behind whatever was created after the backup.** It used
  `mongorestore --drop`, which replaces only the collections the archive
  holds, so a collection added since the backup survived the restore; the
  test knew and worked around it instead of catching it. The script now drops
  the database before loading the archive, takes the backup directory and
  name from the running backups container, accepts the file name as an
  argument, starts Rocket.Chat again whatever happens, and CI runs it: a
  document added after the backup and a collection created after it must both
  be gone once it is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.7.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.5] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.4] - 2026-09-15

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:b096b4cb9269…` to `sha256:9854f7139445…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.3] - 2026-09-10

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:8102f674c3d5…` to `sha256:b096b4cb9269…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.2] - 2026-09-09

### Changed

- **`rocketchat/rocket.chat:8.8.0` moved to `rocketchat/rocket.chat:8.8.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.1] - 2026-09-09

### Security

- **`mongo:7.0` was rebuilt upstream**; the pin moved from `sha256:b6421fd6d1c5…` to `sha256:8102f674c3d5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `rocketchat/rocket.chat` 8.7.1 to 8.8.0.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.0] - 2026-09-02

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Changed

- **Dumps are now single gzip archives** (`mongodump --archive --gzip`)
  instead of directory trees, so a backup is one file to copy, verify,
  and prune. Directory backups from earlier versions still restore with
  plain `mongorestore <dir>/rocketchat`.

### Added

- `rocketchat-restore-database.sh`: interactive restore: lists archives,
  stops Rocket.Chat, `mongorestore --drop --gzip --archive`, starts it.
- CI now waits for the first backup cycle and proves the produced
  archive is readable (plus a readable `tar.gz` for the data backup where
  the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Rocket.Chat bumped 8.1.0 → 8.7.1**, Traefik bumped 3.2 → 3.7:
  Traefik 3.2's Docker client cannot talk to Docker Engine 29 (provider
  retry loop, silent 404s on current hosts). MongoDB moves to the official
  `mongo:7.0` image, digest-pinned. Two deliberate choices here: the
  previously used `mongodb/mongodb-community-server:8.0` image cannot run
  on Linux kernels 6.19+, and MongoDB 8.0 itself crashes on kernels
  6.19-7.0.13 (tcmalloc rseq bug, SERVER-121912): the 7.0 line is
  unaffected and officially supported by Rocket.Chat.
- **All three images pinned by `tag@sha256:digest`.**
- `.env` untracked and gitignored; `.env.example` documents every value,
  and compose fails fast via `${VAR:?}` when required values are unset.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block): `git pull` alone delivers the tested version
  combination; `.env` carries only hostnames and deliberate overrides.
- Backup-loop variables escaped (`$$VAR`) so the container shell resolves
  them at runtime from compose-level defaults; the minimal `.env` is
  hostnames plus Traefik credentials only.
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: actionlint; Trivy scans of all
  three pinned images; weekly `check-pin-freshness` (digest drift +
  Rocket.Chat and Traefik release lag); deploy-and-test that boots the
  full stack with ephemeral credentials, waits for the MongoDB replica set
  and Rocket.Chat healthcheck, and requires `/api/info` to answer with the
  running version through Traefik.

[Unreleased]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.10...HEAD
[2.0.10]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.10.1...v2.0.0
[1.10.1]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.10.0
[1.9.1]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.9.0
[1.8.18]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.7...v1.8.0
[1.7.6]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/rocketchat-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
