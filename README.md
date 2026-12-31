# uFawkesDevX — Developer Experience Plane

uFawkesDevX is the Developer Experience plane of the Fawkes internal
developer platform: Coder provisions cloud IDE workspaces, Backstage
catalogs and scaffolds services, the Score service validates workload specs
and triggers uFawkesPipe, and golden-path Cookiecutter templates give
developers a pre-wired starting point in one command.

**Start here:** [INTENT.md](INTENT.md) — what this repo is, and non-goals.

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│  fawkes-net  (external Docker bridge)                                              │
│                                                                                    │
│                 ╔══════════════════════════════════════════════╗                   │
│                 ║  uFawkesDevX (this repo)                     ║                   │
│                 ║                                              ║                   │
│                 ║  gateway:8000  (nginx:1.27-alpine)           ║                   │
│                 ║  backstage:7007  (our image, SQLite)         ║                   │
│                 ║  score-service:8081/8082  (custom, SQLite)   ║                   │
│                 ║  plugin-manager:8083  (custom build)         ║                   │
│                 ║  coder:7080  (ghcr.io/coder/coder:2.34.3,    ║                   │
│                 ║               built-in Postgres)             ║                   │
│                 ╚══════════════════════════════════════════════╝                   │
│                                        │                                          │
│                     mounts /var/run/docker.sock                                   │
│                                        │                                          │
│                                   Host Docker daemon                              │
│                                        │                                          │
│                           ┌────────────┴────────────┐                            │
│                           │  Ephemeral workspace     │                            │
│                           │  containers (devcontainer│                            │
│                           │  per developer session)  │                            │
│                           └──────────────────────────┘                            │
│                                                                                    │
│  ╔══════════════════════╗   ╔═════════════════════════════════════════════════╗   │
│  ║  uFawkesPipe (Sec)    ║   ║  uFawkesPipe                                    ║   │
│  ║  infisical:8082       ║   ║  woodpecker-server:8000                         ║   │
│  ╚══════════════════════╝   ╚═════════════════════════════════════════════════╝   │
└────────────────────────────────────────────────────────────────────────────────────┘
```

## Services

| Service | Port | Role |
| --- | --- | --- |
| Coder | 7080 | Cloud IDE — provisions ephemeral devcontainer workspaces |
| Backstage | 7007 | Service catalog and scaffolding UI, from [our own image](https://github.com/uFawkes/fawkes-backstage) |
| Dex | 5556 | Signs people in to Backstage. Local test login: `learner@example.com`, password `fawkes-local` |
| Score service | 8081 (API), 8082 (webhooks) | Validates Score workload specs, triggers uFawkesPipe |
| Plugin Manager | 8083 | Manages platform extensions and plugins |
| Gateway | 8000 | Unified entry point — `/api/score`, `/api/plugins` |

You don't need a database. `score-service` and Backstage keep SQLite files on
Docker volumes, and Coder runs its own built-in Postgres
([ADR-0001](docs/adr/0001-no-separate-database-service.md)).

## Quick start

You need Docker with Compose v2, `make` and `git`. Get the code:

```bash
git clone https://github.com/uFawkes/uFawkesDevX.git
cd uFawkesDevX
```

Start it. The second line lets Coder use your Docker socket:

```bash
cp .env.example .env
echo "DOCKER_GID=$(make -s check-gid)" >> .env
make up
```

`make up` returns once every service is healthy. Then open
<http://localhost:7007> for Backstage, and sign in as `learner@example.com` with
the password `fawkes-local`. Coder is at <http://localhost:7080>.
[Live Acceptance](.github/workflows/live-acceptance.yml) runs this second block
every night on a clean Linux machine.

See [docs/quickstart.md](docs/quickstart.md) for the address Coder workspaces
need, and Coder's first run.

## Upgrading to 1.6.x

**Back up before you start 1.6.x.** Its Backstage upgrades your database the
first time it starts, and only a backup takes you back. In your clone, stop the
stack and back up. `make down` keeps your data volumes.

```bash
make down
make backup
```

Then get the new code (`git pull`), rebuild the services and start:

```bash
make build
make up
```

Right after the upgrade, Backstage can refuse your sign-in for a minute or two,
until it has loaded the test login. Wait, then try again.

To go back to 1.5.1, or to see what `make backup` leaves out, read
[Backups](DEPLOYMENT_STRATEGY.md#backups).

## Coder cloud IDE

Coder provisions per-developer devcontainer workspaces on the host Docker
daemon — open a workspace and you're in a container built from your
project's `.devcontainer/devcontainer.json`, no local toolchain setup
required. See [docs/coder-guide.md](docs/coder-guide.md).

## Golden paths

Cookiecutter templates that scaffold a new service pre-wired for this
platform: a pinned devcontainer, a Score workload spec, and a
`.fawkespipe.yml` CI/CD contract. See [docs/golden-paths.md](docs/golden-paths.md).

Deploy one to staging and production on your machine with `make deploy`. See
[docs/local-deploy.md](docs/local-deploy.md).

## Score integration

Score workload specs (`score.yaml`) describe a service declaratively; the
Score service validates them and triggers uFawkesPipe builds. See
[docs/score-integration.md](docs/score-integration.md).

## Eclipse Che

Eclipse Che has been removed from this platform and replaced by Coder.

## Research basis

- CNCF TAG App Delivery, [_Platforms White Paper_](https://tag-app-delivery.cncf.io/whitepapers/platforms/) (2023): platforms reduce cognitive load so developers focus on business value. Golden paths follow from this.
- Noda et al., [_DevEx: What Actually Drives Productivity_](https://dl.acm.org/doi/10.1145/3610285) (ACM Queue, 2023): feedback loops, cognitive load and flow state.
- DORA, [_AI Capabilities Model_](https://dora.dev/ai/capabilities-model/report/) (2025-11-25): quality internal platforms and user-centric focus.

Full findings and sources: [research foundation](https://github.com/paruff/uFawkes.dev/blob/main/docs/research-foundation.md), reviewed quarterly.

## Design and brand

This repo follows the shared Fawkes and uFawkes design reference:
[DESIGN.md](https://github.com/paruff/uFawkes.dev/blob/main/DESIGN.md), with tokens at <https://ufawkes.dev/design/tokens.json>. It is owned by
[uFawkes.dev](https://github.com/paruff/uFawkes.dev).

## License

See [LICENSE](LICENSE).
