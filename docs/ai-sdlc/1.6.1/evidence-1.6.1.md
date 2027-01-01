# Evidence: DevX 1.6.1 starts on a clean Linux host (AC-DEVX-01)

**Traces to:** [`plan.md`](plan.md) → [`spec.md`](spec.md) | Issue: [#146](https://github.com/uFawkes/uFawkesDevX/issues/146)

| | |
| --- | --- |
| Release | [`v1.6.1`](https://github.com/uFawkes/uFawkesDevX/releases/tag/v1.6.1), commit `a57edfd8cc1318b907513dad49bca1c3ad03ccdc` |
| Run | [Live Acceptance 52836226611](https://github.com/uFawkes/uFawkesDevX/actions/runs/52836226611), 2026-12-30, started by the release, passed |
| Host | GitHub-hosted `ubuntu-24.04` runner, image `20261129.29.1`, new for this job |
| Result | `make up` returned with `dex`, `score-service`, `plugin-manager`, `coder`, `backstage` and `gateway` healthy. Compose started no database service |

## What the run did, against the README

The job's "Run the README's Quick start" step reads the start block out of
`README.md` at the tagged commit and runs it unchanged:

```bash
cp .env.example .env
echo "DOCKER_GID=$(make -s check-gid)" >> .env
make up
```

Nothing else runs between the checkout and that block, and the workflow sets no
environment variables or secrets for it.

One README step is stood in for: the job gets the code with `actions/checkout`
at tag `v1.6.1`, not with the README's `git clone` and `cd`. The clone takes
`main`, which was the same commit when `v1.6.1` was released.

After `make up`, the job also checks each endpoint, signs in to Backstage and
runs a deploy, break and recover check. Those are not README start steps.

## Limits

- Linux only. No clean-host run on macOS or Windows is recorded here.
- The runner comes with Docker, Compose, `make` and `git` already installed,
  which are the README's prerequisites, along with much other software
  ([image contents](https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20261129.29)).
- Coder workspaces and Coder's first-run setup
  ([`docs/quickstart.md`](../../quickstart.md)) are not covered.

The same commit passed the nightly run of the same workflow on 2026-12-31
([52954288744](https://github.com/uFawkes/uFawkesDevX/actions/runs/52954288744)).

## Transcript

Selected lines from the job log of run 52836226611, with colour codes and
sub-second timestamps removed. `[...]` marks lines left out. GitHub removes run
logs after a while, so these lines are kept here.

```text
2026-12-30T20:44:28Z Image: ubuntu-24.04
2026-12-30T20:44:28Z Version: 20261129.29.1
[...]
2026-12-30T20:44:29Z HEAD is now at a57edfd chore(main): release 1.6.1 (#213)
[...]
2026-12-30T20:44:30Z + cp .env.example .env
[...]
2026-12-30T20:44:31Z + echo DOCKER_GID=117
2026-12-30T20:44:31Z + make up
2026-12-30T20:44:31Z docker network inspect fawkes-net >/dev/null 2>&1 || docker network create fawkes-net
[...]
2026-12-30T20:45:06Z  Volume "developerd-plugin-registry"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-coder-home"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-backstage-data"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-backstage-plugins"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-score-data"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-score-specs"  Created
[...]
2026-12-30T20:45:06Z  Volume "developerd-score-plugins"  Created
[...]
2026-12-30T20:45:12Z  Container developerd-dex  Healthy
[...]
2026-12-30T20:45:13Z  Container developerd-score  Healthy
2026-12-30T20:45:13Z  Container developerd-plugin-manager  Healthy
[...]
2026-12-30T20:45:15Z  Container developerd-coder  Healthy
2026-12-30T20:45:18Z  Container developerd-backstage  Healthy
2026-12-30T20:45:28Z  Container developerd-gateway  Healthy
2026-12-30T20:45:28Z Services healthy. Use 'make status' to check them
[...]
2026-12-30T20:45:28Z ##[group]Run scripts/live-acceptance.sh
[...]
2026-12-30T20:45:28Z PASS Backstage (http://localhost:7007/.backstage/health/v1/liveness)
2026-12-30T20:45:28Z PASS Coder (http://localhost:7080/healthz)
2026-12-30T20:45:28Z PASS Score API (http://localhost:8081/health)
2026-12-30T20:45:28Z PASS Score webhooks (http://localhost:8082/health)
2026-12-30T20:45:28Z PASS Plugin Manager (http://localhost:8083/health)
2026-12-30T20:45:28Z PASS Gateway (http://localhost:8000/health)
2026-12-30T20:45:28Z ##[group]Run scripts/live-sign-in.sh
[...]
2026-12-30T20:45:28Z PASS learner@example.com signed in and sees 4 systems in the catalog
2026-12-30T20:45:28Z ##[group]Run scripts/live-deploy.sh
[...]
2026-12-30T20:45:53Z PASS deploy, change, break, recover
[...]
2026-12-30T20:46:05Z echo "pipeline-result: success"
[...]
2026-12-30T20:46:05Z pipeline-result: success
```
