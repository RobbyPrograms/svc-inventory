# Apple CI Pipelines - Assignment Writeup

This is my writeup for the take-home. I picked the **CI Pipelines (GitHub Actions)** option out of the three. Below is what I built, how I worked with the LLM, and where it got things wrong.

The deliverable the brief asks for is *"5 separate repositories in which a basic Go application exists with a working CI process."* The 5 repos plus the shared workflow library are all here:

- [RobbyPrograms/svc-inventory](https://github.com/RobbyPrograms/svc-inventory) (this repo)
- [RobbyPrograms/svc-orders](https://github.com/RobbyPrograms/svc-orders)
- [RobbyPrograms/svc-pricing](https://github.com/RobbyPrograms/svc-pricing)
- [RobbyPrograms/svc-reporting](https://github.com/RobbyPrograms/svc-reporting)
- [RobbyPrograms/svc-notifications](https://github.com/RobbyPrograms/svc-notifications)
- [RobbyPrograms/apple-workflows](https://github.com/RobbyPrograms/apple-workflows) - shared reusable workflow used by all 5 above

---

## How I read the problem

5 Go microservices, 3 teams, 3 months. Real question wasn't "can I write a `ci.yml`" - it was "how do I set this up so 5 repos don't drift into 5 different pipelines that all need to be maintained separately."

That framing drove everything else.

## LLM I used

Anthropic **Claude** (via the Cursor IDE agent). I picked it because it was already in my editor so I could iterate on actual files instead of copy-pasting into a chat tab. The brief says LLM choice isn't graded, only that I disclose it.

## How I prompted it (broad -> narrow)

### 1. Broad framing

> "I'm building CI for 5 Go microservices owned by 3 teams in GitHub Actions. What's the cleanest way to structure this so I don't end up maintaining 5 drifting copies of the same pipeline? Walk me through the options before any YAML."

It gave me four options:

1. Per-repo workflows. Simple, drifts.
2. Starter workflow at the org level. Better, still copies.
3. Reusable workflow (`workflow_call`). One repo owns the real pipeline, each service has a thin caller.
4. Composite action. Like 3 but at action granularity.

It recommended option 3 for this scale. Matched my own instinct so I went deeper on it.

### 2. What stages should the pipeline have?

> "For a basic Go microservice what stages should the reusable workflow run, in what order, and why? Keep it minimal, this is a take-home not a prod rollout."

| Order | Stage | Tool | Reason |
| --- | --- | --- | --- |
| 1 | Lint | `golangci-lint` | Style and static errors fail fastest |
| 2 | Test | `go test ./...` | Catch regressions before build |
| 3 | Build | `go build ./...` | Confirm the module compiles cleanly |
| 4 | Docker | `docker build` (no push) | Validate the Dockerfile works |

Kept this order in the actual workflow.

### 3. Trigger

> "Should this run on `push`, on `pull_request`, or both? Assume `main` is protected."

It said both. I pushed back and went with `pull_request` to `main` only since there's no deploy step in this assignment and a real org would gate merges behind PRs anyway. Doubling triggers just burns CI minutes for no extra signal.

### 4. Where does the workflow file live?

This is where I had a real misconception worth recording.

> "I tried adding `.github/workflows/ci.yml` into multiple folders inside the repo to make it trigger more reliably and nothing kicked off. Why?"

The LLM cleared it up: GitHub only discovers workflows at `<repo-root>/.github/workflows/*.yml`. Copies anywhere else are ignored. Also a `pull_request` workflow doesn't run from `git push` alone - a PR has to actually exist targeting the branch listed in `branches:`. I had been pushing to a branch and expecting Actions to fire. It won't until you open the PR.

### 5. Diagram

I asked it to draw the CI flow. It produced something close to the first diagram below (per-repo, inline pipeline). I asked it to redraw with the reusable-workflow pattern, which became the second diagram - that's the one I actually built.

## The diagram it gave me first vs. what I built

### LLM's first cut - each repo carries the whole pipeline

```mermaid
flowchart LR
  subgraph R1[svc-inventory]
    PR1[PR to main] --> CI1[ci.yml]
    CI1 --> L1[Lint] --> T1[Test] --> B1[Build] --> D1[Docker]
  end
  subgraph R2[svc-orders]
    PR2[PR to main] --> CI2[ci.yml]
    CI2 --> L2[Lint] --> T2[Test] --> B2[Build] --> D2[Docker]
  end
  subgraph R3[svc-pricing]
    PR3[PR to main] --> CI3[ci.yml]
    CI3 --> L3[Lint] --> T3[Test] --> B3[Build] --> D3[Docker]
  end
  subgraph R4[svc-reporting]
    PR4[PR to main] --> CI4[ci.yml]
    CI4 --> L4[Lint] --> T4[Test] --> B4[Build] --> D4[Docker]
  end
  subgraph R5[svc-notifications]
    PR5[PR to main] --> CI5[ci.yml]
    CI5 --> L5[Lint] --> T5[Test] --> B5[Build] --> D5[Docker]
  end
```

Easy to start with, hard to keep consistent across 3 teams.

### What I actually built - one reusable workflow, 5 thin callers

```mermaid
flowchart LR
  PR1["PR: svc-inventory"] --> C1[caller ci.yml]
  PR2["PR: svc-orders"] --> C2[caller ci.yml]
  PR3["PR: svc-pricing"] --> C3[caller ci.yml]
  PR4["PR: svc-reporting"] --> C4[caller ci.yml]
  PR5["PR: svc-notifications"] --> C5[caller ci.yml]

  C1 --> RW["apple-workflows go-ci.yml on main, workflow_call, service-name input"]
  C2 --> RW
  C3 --> RW
  C4 --> RW
  C5 --> RW

  RW --> Lint[golangci-lint]
  Lint --> Test["go test ./..."]
  Test --> Build["go build ./..."]
  Build --> Docker["docker build -t service-name:ci ."]
```

Single source of truth. Changing the pipeline for all 5 services is one PR in [apple-workflows](https://github.com/RobbyPrograms/apple-workflows). Each service repo's `ci.yml` is ~13 lines and almost never gets touched.

## Compare and contrast

| Thing | What the LLM suggested first | What I actually shipped | Why |
| --- | --- | --- | --- |
| Where the pipeline lives | Full `ci.yml` per repo with inline steps | One reusable workflow in [apple-workflows](https://github.com/RobbyPrograms/apple-workflows), called by each service | 5 repos x 3 teams = drift risk. Centralizing is the whole point of the exercise |
| Caller file size | 50-80 lines per repo | 13 lines per repo | Less surface area, cleaner code |
| Trigger | `push` + `pull_request` | `pull_request` to `main` only, explicit `types` | No deploy step here, doubling triggers wastes minutes |
| Service identity | Hardcoded repo name | Passed as `service-name` input to the reusable workflow | Same workflow works for all 5 with no per-service branching |
| Stage order | Lint -> Test -> Build -> Docker | Same | It was already right, cheapest failures first |
| Go version | "Latest" | Pinned to `1.22` in the reusable workflow | One upgrade PR moves all 5 services at once |
| Linter | "Some linter, maybe gofmt" | `golangci-lint-action@v6` | Standard choice, covers gofmt + govet + staticcheck in one action |
| Docker | Build and push to a registry | Build only, no push | Brief asks for CI not deploy, no registry creds in scope |
| Branch protection | Not mentioned | Enabled per repo under Settings -> Branches | The workflow alone doesn't stop direct pushes to `main`, see below |
| Where the file lives | Suggested arbitrary paths inside `.github/` | Only under **`<repo-root>/.github/workflows/`** (e.g. `ci.yml`) | Anything else in the tree is ignored, I had to learn this the hard way |

## Where the LLM was wrong or incomplete

A few things it got wrong, in roughly the order they came up:

**1. Workflow file locations.**
The LLM never stressed this hard enough up front: GitHub only loads workflows from **`<repo-root>/.github/workflows/*.yml`**. I duplicated `ci.yml` into other folders in the tree trying to "make it trigger more reliably" and none of those fired because they were not under the repo root `.github` folder. The fix was to delete the dupes and keep a single file at `<repo-root>/.github/workflows/ci.yml`.

**2. Trigger redundancy.**
First answer was both `push` and `pull_request`. For a take-home with no deploy step that just doubles CI minutes for no extra signal. Cut it to `pull_request` only.

**3. Branch protection - the big one.**
This was the most important miss. The LLM told me to add the PR trigger:

```yaml
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
```

...and presented that as sufficient. It is not. The workflow file controls *when CI runs*. It does not stop a developer from pushing directly to `main` and skipping CI entirely. That's a per-repo GitHub setting, not a workflow setting.

I caught this myself and went into each of the 5 service repos and turned on, under **Settings -> Branches -> Branch protection rules** for `main`:

- Require a pull request before merging (no direct pushes to `main`)
- Require status checks to pass before merging, with the `CI` job marked as required
- Require at least 1 reviewer approval (solo take-home so I was approving my own PRs, but the rule was still turned on in each repo)
- Do not allow bypassing the above, including for admins

This is the piece that makes the PR trigger actually mean something. Without it the rest of the pipeline is honor-system.

## Files in this repo

This one (`svc-inventory`) is the reference service. The other four are clones of the same shape with a different `service-name`.

- `main.go` - the Go service, single `/health` endpoint on `:8080` returning `{"status":"ok","service":"svc-inventory"}`. Just enough surface for `go build`, `go test`, and Docker to all have something real to chew on.
- `go.mod` - module declaration, pinned to Go `1.22`, zero deps on purpose so CI is testing the pipeline not third-party libs.
- `Dockerfile` - multi-stage: `golang:1.22-alpine` builder -> `alpine:latest` runtime. Static `CGO_ENABLED=0` binary.
- `.github/workflows/ci.yml` - the 13-line caller:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    if: github.event_name == 'pull_request'
    uses: RobbyPrograms/apple-workflows/.github/workflows/go-ci.yml@main
    with:
      service-name: svc-inventory
```

The shared workflow at [apple-workflows/.github/workflows/go-ci.yml](https://github.com/RobbyPrograms/apple-workflows) declares `workflow_call` with a `service-name` input and runs Lint -> Test -> Build -> Docker on `ubuntu-latest`, each step checking out the caller's code.

## Timeline (what I actually did, in order)

1. Read the brief twice. Noticed it grades thought process not polish, decided up front not to over-engineer.
2. Picked the CI option. Of the three problems this one has the most interesting design tension (5 repos x 3 teams) so it gives me something real to think through.
3. Asked the LLM the broad framing question. Got the four options, agreed on the reusable workflow pattern.
4. Created [apple-workflows](https://github.com/RobbyPrograms/apple-workflows) with `.github/workflows/go-ci.yml` exposing `workflow_call` and a `service-name` input.
5. Built [svc-inventory](https://github.com/RobbyPrograms/svc-inventory) first as the reference service. `main.go` + `go.mod` + `Dockerfile`, pushed.
6. Added the 13-line caller `ci.yml`.
7. Pushed to a branch expecting CI to fire. Nothing happened. Tried duplicating `ci.yml` into other folders. Still nothing. Re-read the trigger config with the LLM and realized two things at once: workflows only live at the repo root under `.github/workflows/`, and `pull_request` doesn't run from a raw `git push` - the PR has to actually exist. Opened a PR, CI ran.
8. Replicated the pattern to the other 4 services: [svc-orders](https://github.com/RobbyPrograms/svc-orders), [svc-pricing](https://github.com/RobbyPrograms/svc-pricing), [svc-reporting](https://github.com/RobbyPrograms/svc-reporting), [svc-notifications](https://github.com/RobbyPrograms/svc-notifications). Each is the same `main.go` + `go.mod` + `Dockerfile` + 13-line `ci.yml`, only `service-name` changes.
9. Realized the LLM hadn't closed the loop on `main`. It told me to add a PR trigger but never told me to actually protect the branch. As written a dev could still push straight to `main` and skip CI entirely. Went into each of the 5 service repos and turned on branch protection (PR required, status check required, 1 approval, no admin bypass). That's the setting that actually makes the PR trigger enforceable.
10. Wrote this document.

## Running this service locally

```bash
go run .
# in another shell:
curl http://localhost:8080/health
# -> {"status":"ok","service":"svc-inventory"}
```

```bash
docker build -t svc-inventory:dev .
docker run --rm -p 8080:8080 svc-inventory:dev
```
