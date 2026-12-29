<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/gpforum-logo-dark.svg">
    <img src="assets/img/gpforum-logo.svg" alt="" width="62">
  </picture>
</p>

<h1 align="center">Gathered Pages</h1>

<p align="center">A self-hosted forum for conversations you can return to.</p>

<p align="center">
  <a href="#quick-start"><strong>Quick start</strong></a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="ARCHITECTURE.md">Architecture</a> ·
  <a href="#production">Production</a>
</p>

<p align="center">
  <img src="assets/img/gathered-pages.webp" alt="Ivory pages fan out from a terracotta cover." width="560">
</p>

**In development.** Try it locally with Perl, Mojolicious and PostgreSQL.
Check [release readiness](#status) before deploying.

## Requirements

You need [Perl 5.40 or newer](cpanfile), App::cpm, Carton and PostgreSQL 16, 17 or 18.

<details>
<summary>Install host packages on Linux, FreeBSD or macOS</summary>

Debian 13 or Ubuntu 26.04:

```sh
sudo apt install perl build-essential cpanminus libpq-dev libssl-dev zlib1g-dev postgresql postgresql-client
sudo cpanm -M https://cpan.metacpan.org/ App::cpm Carton
```

FreeBSD (client only):

```sh
sudo pkg install perl5 p5-App-cpanminus postgresql16-client
sudo cpanm -M https://cpan.metacpan.org/ App::cpm Carton
```

macOS with Homebrew:

```sh
brew install perl cpanminus postgresql@18 pgvector
brew services start postgresql@18
export PATH="$(brew --prefix postgresql@18)/bin:$PATH"
"$(brew --prefix)/bin/perl" "$(brew --prefix cpanminus)/bin/cpanm" -M https://cpan.metacpan.org/ App::cpm Carton
```

</details>

## Quick start

Clone the [repository](https://github.com/gipidevdor/GatheredPages) and open its directory.
These commands create a local forum and its first administrator. On macOS, omit `sudo` from the setup command.

```sh
make install-deps-postgres                         # cpm installs from cpanfile.snapshot into local/
sudo bin/gpforum setup --environment development   # macOS: without sudo
gpforum admin create --email you@example.com --username you
gpforum start --foreground                         # http://127.0.0.1:3000
```

Open [your forum](http://127.0.0.1:3000). In development, mail goes to the
terminal. To see the verification link for a new account, run this in another
terminal from the same directory:

```sh
bin/gpforum outbox --once
```

Run `gpforum` to list commands or [`gpforum doctor`](docs/ops/doctor.md) to
diagnose setup problems. To test a clean clone, run `make fresh-checkout`.

<details>
<summary>Perl selection and setup files</summary>

Use `make perl-runtime` to see which Perl the installer will use. Select a build
on `PATH` or set `GPFORUM_PERL=/absolute/path/to/perl`. Distribution Perl,
Homebrew, perlbrew, plenv, asdf and custom builds are supported. Dependencies in
`local/` match the runtime’s ABI and CPU architecture.
[Perl runtime selection](docs/ops/perl-runtime.md)

Setup adds `gpforum` to your `PATH` and asks for the address, database and mail
settings. Press Enter to accept each suggestion. It generates secrets, writes
`/etc/gpforum/gpforum.env` (under `$(brew --prefix)/etc` on macOS), creates
the database and applies migrations. You can safely repeat setup.

</details>

## What it does

**Conversations.** Start a thread or poll, quote a reply or react to a post.
Drafts save automatically. Preview your post as you write and review its
revisions after publication.

**Discovery.** Find related threads as you write, search titles and posts,
browse tags, organise bookmarks in folders and follow threads or categories.

**Moderation.** Invite members, approve registrations and review first
posts. Moderators can watch words, automate checks, set timed suspensions, ban IP
addresses and reverse decisions. A hash-chained audit trail records actions.

**Members.** Read in English or Italian with light, dark or high-contrast themes
and keyboard navigation. Members can use
[passkeys](docs/passkeys-registration.md) and TOTP, verify accounts, set avatars,
exchange direct messages, ignore users, subscribe to digests and unsubscribe
with one click. Members can export their data and request erasure.

<details>
<summary>Files, protocols and integrations</summary>

- ClamAV scans images, PDFs and text files up to 25 MiB before delivery.
- [Community protocols](docs/ops/community-protocols.md) include Atom feeds,
  mbox export, Ed25519-signed revisions, mail replies, WebSub and a Gemini mirror.
- [Integrations](docs/integrations.md) support YouTube, Vimeo, GitHub, GitLab,
  Codeberg, Facebook, Instagram, Spotify, Apple Music, Wikipedia and Mathematics.
  Players load on click. Administrators can allow specific Mastodon and PeerTube
  instances, announce selected threads on Discord, moderate feeds and enable OIDC.

</details>

## Production

[Check release readiness](#status) before deploying. For a fresh Debian 13 or
Ubuntu 26.04 host, replace `forum.example.org`, `EMAIL` and `NAME` with your own
values. The [deployment guide](docs/DEPLOYMENT.md) also covers FreeBSD and macOS.

```sh
sudo apt install git perl build-essential cpanminus libpq-dev libssl-dev zlib1g-dev \
  postgresql nginx certbot python3-certbot-nginx clamav-daemon clamav-freshclam
sudo cpanm -M https://cpan.metacpan.org/ App::cpm Carton

sudo git clone https://github.com/gipidevdor/GatheredPages.git /opt/gpforum
sudo /opt/gpforum/bin/gpforum setup
sudo gpforum service print --to /etc/systemd/system
sudo systemctl daemon-reload && sudo systemctl enable --now gpforum gpforum-outbox gpforum-scheduled-jobs.timer gpforum-partition-maintenance.timer
sudo certbot certonly --nginx -d forum.example.org
sudo gpforum service print nginx --to /etc/nginx/sites-enabled
sudo nginx -t && sudo systemctl reload nginx
sudo -u gpforum gpforum admin create --email EMAIL --username NAME
```

Use `gpforum` for checks, backups and upgrades. Manage forum and plugin
settings in the admin console.

The generated nginx and Caddy configurations connect to the prefork manager
over a Unix socket. Local PostgreSQL connections use
[peer authentication](docs/DEPLOYMENT.md#unix-socket-mode). Mail goes through
`sendmail` unless you specify `smtp HOST:PORT USER` during setup. Set ClamAV’s
`StreamMaxLength` to `251M`. See the [environment settings](deploy/gpforum.env.example).

## How it is built

Gathered Pages runs as one Mojolicious application. It renders HTML on the server
and also serves JSON on read routes. **Mojo::Pg** calls typed, versioned
PostgreSQL functions for reads and writes. PostgreSQL stores the data and
provides full-text search.

[Architecture](ARCHITECTURE.md) · [Decision records](docs/adr/README.md) · [Performance evidence](docs/architecture/sql-functions-performance.md)

<details>
<summary>Runtime, storage and security</summary>

- Persistent workers use `Mojo::Reactor::EV` with epoll on Linux and kqueue on
  macOS and FreeBSD. Startup verifies the [backend](docs/ops/reactor-backend.md)
  and compiles templates before forking. [HTTP benchmarks](benchmarks/README.md#complete-http-workload)
  check each serving worker.
- Asynchronous queries and transactions run alongside requests. Bounded
  subprocesses handle costly CPU work and synchronous workflows. The web
  process holds cache and realtime state.
  [Deployment limits](docs/DEPLOYMENT.md)
- A [restricted login](docs/ops/sql-api-role.md) can limit access to the
  `api.*_vN` catalogue. Maintainers use DBIx::Class for historical fixtures
  and comparisons. [ADR 0174](docs/adr/0174-mojo-pg-is-the-runtime-stored-function-transport.md)
- Writes commit data, events and audit records together. Outbox workers retry
  delivery. Process-local caches and optional GlifiStore caches can be rebuilt
  from PostgreSQL.
- Search uses `pg_trgm`, keyset pagination and optional
  [pgvector semantic search](docs/ops/hybrid-search.md).
- Argon2id, server sessions, CSRF protection and authorization cover the web
  interface, search, feeds, files and realtime updates. The [OWASP ASVS 5.0 target](docs/adr/0149-owasp-asvs-5-is-the-security-bar.md)
  is L2, with L3 for accounts and moderation.

</details>

## Status

A release requires passing quality gates and evidence from the target deployment.

| Target | Remaining qualification |
| --- | --- |
| Private beta | Staging TLS, mail delivery and representative load |
| Public production | Beta qualification, an attachment restore drill and a rehearsed rollback |

There is no tagged release or independent security review yet.
Use the [release criteria](ROADMAP.md#release-readiness) and dated
[readiness review](docs/release/readiness-review.md) to assess a deployment.
Focused checks and historical benchmarks apply to the revisions they tested.

## Contributing

Read the [contribution guide](CONTRIBUTING.md) and run `make check` before
opening a pull request. `make integration` runs the PostgreSQL suite on
temporary clusters. Measure HTTP performance with `script/benchmark-http` and
profile Perl code with `script/profile-nytprof`.

Report vulnerabilities privately through [SECURITY.md](SECURITY.md).

[Contributors](CONTRIBUTORS.md) · [Changelog](CHANGELOG.md) · [Support](SUPPORT.md) · [Governance](GOVERNANCE.md) · [Code of conduct](CODE_OF_CONDUCT.md)

[CI results](https://github.com/gipidevdor/GatheredPages/actions/workflows/ci.yml) · [Roadmap](ROADMAP.md) · [About the name](docs/BRANDING.md) · [Artwork](assets/source/README.md) · [BSD-3-Clause](LICENSE)
