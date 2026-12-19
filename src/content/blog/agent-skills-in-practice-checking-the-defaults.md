---
title: "Agent skills in practice: how CI checks the skills, and whether the defaults are used"
description: "A follow-up on AeroFlow's agent skills after the rollout to the services: what the sync workflow actually checks on every pull request, how it catches a repo that drops a default skill, what it deliberately doesn't check (AGENTS.md, the pin itself), and what the weekly bump looked like in practice."
pubDate: 2026-12-19
author: Tony Joanes
tags:
  - platform-engineering
  - ai
  - github-actions
  - golden-path
  - adr
---

Last month I wrote about [how AeroFlow gives AI coding agents its standards](/site-customer/engineering/agent-skills-the-right-way-the-easy-way/): one versioned [agent-skills](https://github.com/aeroflow-air/agent-skills) repo, a short `AGENTS.md` per repo, and a sync workflow that keeps each repo's copy honest. At that point only the [service template](https://github.com/aeroflow-air/template-dotnet-service) had it.

Since then the three services have adopted it, the first weekly bump has run, and a few of the "not done yet" items from that post are done. So this post is about how it works in practice: what the workflow actually checks, and in particular how I check that a repo is still using the **default** skills rather than quietly dropping them.

![Diagram: the platform-owned agent-skills v0.2.1 repo, with default-set.txt, and aeroflow-workflows v0.7.0 feed a service repo's .agent-skills.yaml pin and its synced .claude/skills/aeroflow-* copy. On every pull request, check 1 compares that copy with default-set.txt minus exclude, and a note says it trusts .agent-skills.yaml and never reads AGENTS.md. Check 2, build-and-test, guards the code with the ServiceDefaults analysers and the observability, health and domain purity tests. A dashed box shows that changing the pin or AGENTS.md is left to review.](/site-customer/images/engineering/agent-skills-in-practice/agent-skills-checks.svg)

*How the platform source, a service repo and the two pull request checks fit together. The editable source is [`agent-skills-checks.excalidraw`](/site-customer/images/engineering/agent-skills-in-practice/agent-skills-checks.excalidraw).*

## Where things stand now

- [`svc-gate-allocation`](https://github.com/aeroflow-air/svc-gate-allocation/pull/22), [`svc-baggage-reclaim`](https://github.com/aeroflow-air/svc-baggage-reclaim/pull/17) and [`svc-flight-status`](https://github.com/aeroflow-air/svc-flight-status/pull/17) adopted the skills, `AGENTS.md`, CODEOWNERS and the domain purity tests on 22 November.
- [agent-skills v0.2.1](https://github.com/aeroflow-air/agent-skills/releases/tag/v0.2.1) was released the same day. It changed one step in `aeroflow-new-service-checklist`, because the template's new `DomainPurityTests` fail on an empty `Domain/`.
- The template and all three services are pinned to v0.2.1.

The files involved are the same in every service repo:

```
.agent-skills.yaml                 the pin: source, version, which skills, which are excluded
.claude/skills/aeroflow-*/SKILL.md  the pinned copy agents read
AGENTS.md                          the repo's non-negotiables (CLAUDE.md is just "@AGENTS.md")
.github/workflows/agent-skills.yml thin caller of the shared sync workflow
.github/CODEOWNERS                 platform team owns the agent files
```

## The default set

The "defaults" are defined in one place, [`default-set.txt`](https://github.com/aeroflow-air/agent-skills/blob/main/default-set.txt) in `agent-skills`:

```
aeroflow-add-endpoint
aeroflow-add-queue-consumer
aeroflow-add-otel-tracing
aeroflow-write-decision-record
aeroflow-new-service-checklist
```

A repo asks for them with `skills: default`. The template does exactly that:

```yaml
# template-dotnet-service/.agent-skills.yaml
source: aeroflow-air/agent-skills
version: v0.2.1
skills: default
exclude: []
```

The three services use the same file with one difference:

```yaml
# svc-gate-allocation/.agent-skills.yaml
source: aeroflow-air/agent-skills
version: v0.2.1
skills: default
exclude: [aeroflow-new-service-checklist]   # for creating a service from the template; this one exists
```

That is the pattern I wanted: a service takes the defaults, and anything it doesn't want is an exclusion with a reason next to it, visible in one file. `aeroflow-new-service-checklist` only makes sense while a service is being created, so an existing service excludes it.

## What the check does on every pull request

Each repo has a thin caller, `.github/workflows/agent-skills.yml`, identical in the template and all three services. On pull requests it calls the shared workflow in check mode:

```yaml
check:
  if: github.event_name == 'pull_request'
  uses: aeroflow-air/aeroflow-workflows/.github/workflows/sync-agent-skills.yml@v0.7.0
  with:
    mode: check
    workflows_ref: v0.7.0   # keep in sync with the uses: pin above
  permissions:
    contents: read
```

The reusable [sync-agent-skills.yml](https://github.com/aeroflow-air/aeroflow-workflows/blob/main/.github/workflows/sync-agent-skills.yml) reads the pin, checks out `agent-skills` **at the pinned tag**, and runs [`scripts/sync_agent_skills.py check`](https://github.com/aeroflow-air/aeroflow-workflows/blob/main/scripts/sync_agent_skills.py). The script works out what the repo should have:

```python
def expected_skills(pin: Pin, source_dir: Path) -> list[str]:
    if pin.skills == "default":
        default_set = source_dir / "default-set.txt"
        ...
        names = [line.split("#", 1)[0].strip() for line in default_set.read_text(encoding="utf-8").splitlines()]
        names = [n for n in names if n]
    else:
        names = list(pin.skills)
    ...
    selected = [n for n in names if n not in pin.exclude]
```

So "the defaults" are resolved from the pinned release's own `default-set.txt`, minus the repo's `exclude` list. The comparison then goes both ways:

- every expected skill must be present, and every file in it must be byte-for-byte the released file;
- every `aeroflow-*` folder that is present must be expected, so an excluded skill left behind, or a squad skill using the reserved prefix, is drift too.

## Trying to get past it

To see exactly what counts as "defaults are used", I cloned `svc-gate-allocation` and ran the same check script locally against `agent-skills` v0.2.1, changing one thing at a time:

| Change in the service repo | Result |
|---|---|
| Nothing (baseline) | Pass: `in sync with aeroflow-air/agent-skills@v0.2.1` |
| Delete `.claude/skills/aeroflow-add-otel-tracing` | Fail: `drift: aeroflow-add-otel-tracing: missing` |
| Add a line to `aeroflow-add-endpoint/SKILL.md` | Fail: `drift: aeroflow-add-endpoint/SKILL.md: differs from v0.2.1` |
| Remove `aeroflow-new-service-checklist` from `exclude` without adding the folder | Fail: `drift: aeroflow-new-service-checklist: missing` |
| Add `aeroflow-add-queue-consumer` to `exclude` but leave its folder | Fail: `unexpected managed folder (excluded in .agent-skills.yaml)` |
| Add a squad skill called `aeroflow-mine` | Fail: `squad-owned skills must not use the 'aeroflow-' prefix` |
| Add a squad skill called `gate-add-endpoint` | Pass, and the sync never touches it |
| Delete `.agent-skills.yaml` | Fail: exit code 2 (bad config) |
| Replace `skills: default` with `skills: [aeroflow-add-endpoint]` and delete the other three | **Pass** |
| Replace `AGENTS.md` and `CLAUDE.md` with one line each | **Pass** |

The first rows are the check doing its job. A repo on `skills: default` can't lose a default skill, edit one, or keep one it excluded, without the pull request going red.

The last two rows are the interesting ones.

## What the check doesn't check

**The pin itself.** The drift check proves the copy matches what the repo *declares*. If a repo declares less than the defaults, the check happily agrees with it. Switching from `skills: default` to an explicit list is allowed by design: the pin format supports a list, and ADR-0023 lets squads choose which platform skills they don't want. But it means the defaults are only guaranteed for repos that stay on `skills: default`.

**`AGENTS.md`.** The sync only looks at `.claude/skills/aeroflow-*` and the pin file. Nothing compares `AGENTS.md` with anything, and there is no central copy to compare it with, because each service writes its own domain, layout and topics into it. The 40-line limit is only linted for `agent-skills`'s own `AGENTS.md`, by [`scripts/check_skills.py`](https://github.com/aeroflow-air/agent-skills/blob/main/scripts/check_skills.py). The template's is 42 lines and baggage-reclaim's is 41.

For both, the guard is review, not a build failure. [`CODEOWNERS`](https://github.com/aeroflow-air/template-dotnet-service/blob/main/.github/CODEOWNERS) lists the agent files:

```
/.claude/skills/aeroflow-*/   @aeroflow-air/platform @tonyjoanes
/.agent-skills.yaml           @aeroflow-air/platform @tonyjoanes
/AGENTS.md                    @aeroflow-air/platform @tonyjoanes
/CLAUDE.md                    @aeroflow-air/platform @tonyjoanes
/.github/CODEOWNERS           @aeroflow-air/platform @tonyjoanes
```

The file itself says the catch: "Code owner review is only required if branch protection turns it on." It isn't turned on. On the template, gate-allocation and flight-status, `main` requires `build-and-test / build-and-test` and nothing else; baggage-reclaim's `main` has no branch protection at all. And `check / check`, the skills check, isn't a required check anywhere yet. So today a change to the pin or to `AGENTS.md` gets a platform owner listed on the pull request, and a reviewer has to notice it.

That is the honest answer to "how do you check the defaults are used": the workflow enforces **the defaults as the repo declares them**, and review covers **what the repo declares**. If I wanted the first part to cover the second, the fix is small: fail check mode when `skills` isn't `default` unless the repo is on an allow-list, and make `check / check` required. I haven't done either yet.

## The instructions and the code are checked separately

Even a perfect skills check only proves what the agent reads. Whether the code follows it is a different question, answered by the build:

- **`AeroFlow.ServiceDefaults` 0.1.1** ships its analyser settings to every consumer. `CA1848` and `CA2254` (use `[LoggerMessage]`, constant templates) and `RS0030` (`Console`, `Debug.WriteLine` banned) are build errors.
- **`ObservabilityContractTests`** and **`HealthEndpointTests`** prove the service really calls the defaults: the platform request log with its required fields, a business event at 10,000, and `/health` and `/alive` up.
- **`DomainPurityTests`** check the compiled domain for logging, I/O, HTTP, data access, hosting, ServiceDefaults, other layers and clock reads. They also fail if the service has no domain types at all, so the rules can't pass by checking nothing.

The repo's `AGENTS.md` marks which rules are which with `* = enforced by build or CI`. That habit matters more than any single check: it tells an agent, and a reviewer, which lines are backed by a failing build and which rely on review.

## The weekly bump, as it actually went

The same caller runs bump mode on a schedule (`23 6 * * 1`) and by hand:

```yaml
bump:
  if: github.event_name != 'pull_request'
  uses: aeroflow-air/aeroflow-workflows/.github/workflows/sync-agent-skills.yml@v0.7.0
  with:
    mode: bump
    workflows_ref: v0.7.0
  permissions:
    contents: write
    pull-requests: write
```

The first scheduled run after v0.2.1, on Monday 23 November, did most of the job. In the template it logged `Pinned v0.2.0, latest v0.2.1`, re-synced five skills and pushed `chore/agent-skills-sync`. Then it failed:

```
pull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests (createPullRequest)
```

The branch was there, but the organisation doesn't let Actions open pull requests, so I opened them by hand: [template #28](https://github.com/aeroflow-air/template-dotnet-service/pull/28), [gate-allocation #25](https://github.com/aeroflow-air/svc-gate-allocation/pull/25), [baggage-reclaim #19](https://github.com/aeroflow-air/svc-baggage-reclaim/pull/19) and [flight-status #20](https://github.com/aeroflow-air/svc-flight-status/pull/20). The template's changed the pin and the checklist skill. The services changed only the pin, because the one skill v0.2.1 touched is the one they exclude. The skills check passed on all four.

Since then the scheduled runs on 30 November, 7 December and 15 December have all succeeded with `Already on the latest release and in sync.`

The earlier post listed a different bump problem: a pull request opened with `GITHUB_TOKEN` doesn't start CI. That one is still true, but it isn't what bit us. The permission to open the pull request at all came first.

## Day to day

- **Platform team:** writes and releases skills in `agent-skills`, owns the shared workflow, and reviews changes to the pin, `AGENTS.md` and the `aeroflow-*` folders.
- **Squad:** pins a version, stays on `skills: default` unless it has a reason not to, records any exclusion with a comment, and names its own skills without the `aeroflow-` prefix. Upgrading is reviewing the bump pull request, not editing files.
- **Agents:** read `AGENTS.md` first, then the skill whose "Use when" matches the task. The AI review prompt on `aeroflow-workflows` `main` now points at `AGENTS.md` too, but that change isn't in a release yet, and all four repos still call `ai-code-review.yml@v0.5.0`, whose prompt says "follow the repo's CLAUDE.md" and asks for "minimal API conventions". `CLAUDE.md` imports `AGENTS.md`, so the reviewer still reaches the rules, but it is being told the wrong thing about the HTTP edge until the callers move.

## Still not done

- `check / check` is not a required check, and code owner review is not required.
- Nothing fails a repo that moves off `skills: default` without using `exclude`.
- Nothing checks `AGENTS.md`, beyond review.
- The weekly bump can't open its own pull request until the organisation allows Actions to create them, or a GitHub App token is configured.
- The AI review callers are still on v0.5.0, and the `AGENTS.md` prompt fix is unreleased.

The pattern still holds: publish the standard once, version it, let squads opt out visibly, and check the copy on every pull request. What using it has taught me is to be precise about *which* question each check answers. The drift check answers "does this repo have the skills it says it has?" Whether it says it has the defaults, and whether its `AGENTS.md` still says the right things, is a review question today, and I'd rather say that out loud than let a green check imply more than it proves.
