---
layout: post
title: "Software factories: how software gets built with AI agents in 2026"
date: 2026-12-19
tags: ai agents llm devops software-engineering
description: "What a “software factory” means in the age of AI agents, where the term “dark factory” comes from, which practices actually work (specs, ADRs, AGENTS.md, parallel agents, verification gates) and how to build a small factory of your own without a big budget."
thumbnail: assets/img/posts/ai-software-factories/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

Two years ago "AI for programming" meant suggesting the next line in your editor.
At the end of 2026 more and more teams talk about a **software factory**: a system where AI agents
pick tasks from the backlog, write code, run tests and open pull requests, while people mostly
define _what_ should be built and check _whether_ it was built right.

There is a lot of marketing around the topic, so in this post I try to separate what can be verified
from what is promised. I cover:

- where the term comes from and what a "dark factory" is,
- Dan Shapiro's five levels of autonomy,
- the building blocks of a factory,
- the role of ADRs, the written records of architecture decisions,
- the main trends of 2026 and what the data does (and does not) say,
- how to build a small factory in your own project, step by step.

{% include figure.liquid path="assets/img/posts/ai-software-factories/hero-en.svg" class="img-fluid rounded z-depth-1" alt="Comic: tickets ride a conveyor belt into a factory that spits out piles of pull requests, while a panicked developer asks who is going to review it all" zoomable=true %}

## Where does the term come from?

The idea of a "software factory" is much older than LLMs. Bob Bemer wrote about it as early as 1968,
and in the 1970s and 1980s companies such as Hitachi and Toshiba built "factories" based on
standardization, code reuse and a strictly defined process. The goal was the same as today:
make software production repeatable instead of dependent on individual craftsmen.

In 2026 the term came back with a new meaning. Two texts from early in the year shaped it:

- **Dan Shapiro**, [_The Five Levels: from Spicy Autocomplete to the Software Factory_](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)
  (January 23, 2026): an autonomy scale modeled on self-driving car levels.
  This is where the term **dark factory** comes from.
- **StrongDM**, [_Software Factories And The Agentic Moment_](https://factory.strongdm.ai/)
  (Justin McCarthy, February 6, 2026): a description of a working factory with two radical rules:
  _"Code must not be written by humans"_ and _"Code must not be reviewed by humans"_.

A good working definition comes from the [awesome-software-factories](https://github.com/varun1505/awesome-software-factories)
list: systems that run AI coding agents autonomously, in parallel and in loops to turn a backlog
into working software. It immediately adds an important caveat: **a single agent in a terminal
is not a factory yet**. A factory starts when work flows through a repeatable process without
someone steering every step by hand.

### Why "dark factory"?

It is a reference to manufacturing. _Lights-out manufacturing_ means plants where robots work
without people, so you can turn the lights off. In software, a "dark factory" is a system that takes
a specification in and delivers working software out, with no human writing or reading the code.

## Five levels of autonomy

Shapiro's scale structures the conversation well, because it lets you ask "which level are we at?"
instead of arguing about whether you "use AI":

| Level | Car analogy                | What the work looks like                                                                             |
| ----- | -------------------------- | ---------------------------------------------------------------------------------------------------- |
| 0     | "Your parents' Volvo"      | The code is entirely yours. AI at most suggests syntax.                                              |
| 1     | Cruise control, lane-keep  | You hand off discrete, narrow tasks: "write a unit test for this function".                          |
| 2     | Highway autopilot          | You pair-program with AI in a continuous conversation. The author puts 90% of "AI-native" devs here. |
| 3     | A Waymo with safety driver | The agent writes, you read. "Your life is diffs." Almost everyone tops out at this level.            |
| 4     | Robotaxi                   | You write a spec, leave for a few hours, come back and check that the tests pass.                    |
| 5     | Dark factory               | A black box turns specs into software. No human is needed in the loop.                               |

{% include figure.liquid path="assets/img/posts/ai-software-factories/levels-en.svg" class="img-fluid rounded z-depth-1" alt="Six-panel comic: levels of autonomy from writing everything by hand to a dark factory where robots work with the lights off" zoomable=true %}

Shapiro himself writes that almost everyone tops out at level 3. In practice most teams are at
level 2–3 and move individual processes (dependency updates, migrations, linter fixes) to level 4.
Level 5 is still the domain of experiments and small teams building from scratch.

## What a factory is made of

Product names change, but the architecture in different companies' write-ups is surprisingly similar.
You can draw it as a production line:

```text
 Input              Planning           Execution             Verification          Output
┌──────────┐      ┌───────────┐      ┌──────────────┐      ┌────────────────┐     ┌──────────┐
│ issue    │      │ spec      │      │ agent #1     │      │ tests, lint    │     │ PR +     │
│ bug      │ ───► │ plan      │ ───► │ agent #2     │ ───► │ scenarios      │ ──► │ evidence │
│ feedback │      │ tasks     │      │ agent #N     │      │ review (AI/    │     │ (logs,   │
└──────────┘      └───────────┘      │ (sandboxes)  │      │ human)         │     │ traces)  │
                                     └──────────────┘      └────────────────┘     └──────────┘
          ▲                                                         │
          └──────────────────── feedback, fixes ◄───────────────────┘
```

Underneath sits a "utilities" layer the factory cannot run without:

1. **Context for agents.** Files such as [`AGENTS.md`](https://agents.md/) (or `CLAUDE.md`)
   describe how to build the project, how to run the tests and what the conventions are. It is the
   work instruction for every new "worker" that shows up in the project with no memory.
2. **Specifications.** Instead of the prompt "add Google login" the agent gets a document
   with requirements, acceptance criteria and a plan. That is the core of _spec-driven development_ (more below).
3. **Architecture decisions (ADRs).** The spec says _what_ to build in this task.
   ADRs say _within which boundaries_ every task is built, and _why_. They get their own section below.
4. **Isolation.** Each agent works in its own `git worktree`, container or remote sandbox,
   so parallel tasks don't step on each other's files and the agent has no access to production.
5. **Tools and permissions.** Access to the repository, the tracker, documentation or a test database
   usually goes through [MCP](https://modelcontextprotocol.io/) (_Model Context Protocol_).
   Secrets are injected centrally, not pasted into the agent's configuration.
6. **Verification.** Tests, static analysis, security scanners, review by a second model
   and, in more mature factories, scenario tests in a realistic environment.
7. **Observability and budget.** Logs of every agent session, token cost, limits per team.
   Without them you know neither _why_ the agent did something nor _how much_ it cost.

### How StrongDM does it

StrongDM's write-up is interesting because it goes the furthest and is honest about the problems.
A few ideas worth knowing even if you don't plan to remove humans from review:

- **Scenarios as a "holdout set".** Tests written by the agent in the same repository can be
  "gamed" by the agent (code fitted to the test, not to the requirements). So StrongDM keeps
  end-to-end scenarios outside the codebase, the way machine learning keeps the test set away from training.
- **"Satisfaction" instead of green/red.** The result is the fraction of runs that likely satisfy
  the user, not a binary "tests passed".
- **Digital Twin Universe.** Behavioral clones of external services (Okta, Jira, Slack, Google Docs
  and others) where agents can safely test thousands of scenarios.
- **Cost as a metric.** The post states a provocative rule: if you haven't spent at least $1,000
  on tokens today per human engineer, your factory has room for improvement. It is a statement of
  philosophy, not a measured result, but it shows how the economics change in a factory:
  generating code gets cheaper, verifying it gets more expensive.

## The main trends of 2026

### 1. Agents moved into the background

The most visible change of the year: an agent is no longer a chat window in the editor, it is
a process that runs on its own. You start it from an issue, a PR comment, a cron job or a CI pipeline,
and it comes back with a finished pull request. Tools such as Claude Code, OpenAI Codex,
GitHub Copilot coding agent, Google Jules and Devin do this, and large companies build their own systems on top of them.

The year-end roundup from [Latent Space](https://latent.space/p/top-5-ai-dev-trends-2026/) quotes
company claims: Ramp's internal agent reportedly accounts for about 75% of merged PRs, and at Uber
for over 70%. These are numbers reported by the companies themselves, but the direction is clear.
The same article notes, however, that the real "dark factory" is still in the future and most
companies run a **"dim factory"**, where a human enters the loop at selected points.

### 2. Review became the bottleneck

{% include figure.liquid path="assets/img/posts/ai-software-factories/bottleneck-en.svg" class="img-fluid rounded z-depth-1" alt="Comic: a developer at a desk under a tower of pull requests while robots keep adding more" zoomable=true %}

When code is produced faster than people can read it, the problem moves to verification.
Latent Space quotes LinearB data (8.1M PRs): agent PRs wait longer for the first look and get merged
less often than human-written ones. Faros AI reports a sharp increase in review time.
The industry's answers are:

- **AI review as the first filter** (a second model looks for bugs before a human does),
- **smaller, better-described PRs** with evidence: a test log, a screenshot, a recording,
- **risk as the criterion**: a documentation change goes through automatically,
  a change in the payments module always goes to a human.

One factory guide put it this way: most teams scaled the agents that write code, not the checks
that tell whether the code works.

### 3. Spec-driven development

If the agent does what you write, the quality of the result depends on the quality of the description.
Hence the popularity of **spec-driven development**: first a specification (requirements, acceptance
criteria, constraints), then a technical plan, then a task list, and code only at the end.
The spec lives in the repository next to the code and is versioned.

The most popular tool in this category is [GitHub Spec Kit](https://github.com/github/spec-kit),
and IDEs such as AWS Kiro build a similar flow in. It is not a big conceptual revolution, more a return
to the well-written ticket, except that now someone (something) actually reads it cover to cover.

### 4. Standards: AGENTS.md, MCP, Skills

2026 was also a year of tidying up the ecosystem. [MCP](https://modelcontextprotocol.io/) became
the standard way to connect tools to agents, [AGENTS.md](https://agents.md/) a shared format for
agent instructions in a repository, and "skills" (packages of instructions and scripts loaded on demand)
a way to teach an agent company-specific procedures. As a result, configuration stops being tied to a single vendor.

### 5. Security and cost

An agent with access to a terminal, the internet and secrets is a new attack surface. Prompt injection
through issue content, malicious dependencies and leaked tokens are no longer theory, so running agents
in sandboxes, with domain allowlists and minimal permissions, became the norm.

The second topic is money. Token spend per developer is clearly growing, and companies have started
introducing limits per tool and per person. The cost of an agent session is now an ordinary metric,
just like CI pipeline duration.

## What does the data say?

It pays to keep a cool head here, because most numbers floating around come from tool vendors.

- **METR (2025).** A [randomized study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
  of experienced open-source developers found that with early-2025 AI tools they worked **slower**,
  even though they believed they were faster. The study concerns older tools and very mature projects,
  but it shows that a subjective feeling of speed is weak evidence.
- **DORA (2025).** The [DORA](https://dora.dev/) report describes AI as an **amplifier**: teams with
  good practices (small changes, solid tests, fast feedback) gain, while for the others AI speeds up
  the chaos too. The report linked AI adoption to higher throughput, but also to lower delivery stability.
- **Company claims.** "3–5× faster", "75% of PRs from agents", "engineers no longer write code".
  These may be true stories, but they are not independent measurements. I treat them as a signal
  of direction, not as a benchmark.

My takeaway: a factory won't fix a weak process, it will speed it up. If you don't have tests,
CI and code review today, start there before adding five agents.

## ADRs: the factory's memory of decisions

In my day-to-day work I mostly deal with ADRs, and this is the part I miss most in write-ups about
software factories. Specs, tests and pipelines get plenty of attention, while the question
_how is the agent supposed to know why the system looks the way it does_ is usually skipped.

### What is an ADR?

An **ADR** (_Architecture Decision Record_) is a short document describing **one** significant
architecture decision: the context it was made in, what was decided and what the consequences are.
The format was popularized by Michael Nygard in 2011 in the post
[_Documenting Architecture Decisions_](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
A few rules make it work:

- ADRs live **in the repository**, next to the code, usually in `docs/adr/`, and are numbered:
  `0001-use-postgresql.md`, `0002-...`.
- Each one has a **status**: `Proposed`, `Accepted`, `Deprecated` or `Superseded`.
- An ADR is **immutable**. Changing a decision means a new ADR that _supersedes_ the old one
  (the old one gets `Superseded by ADR-0015`). That keeps the history of decisions readable.
- It is **short**. One page, not architecture documentation.

### Why ADRs matter more in a factory than ever

**Code shows _what_, an ADR shows _why_.** The agent sees all the code, but not the conversations
after which the team picked one solution over another. Without them it will happily "fix" a deliberate
decision: replace a hand-written SQL query with the ORM "because it's more readable", add a second
date library or move logic back to where it was deliberately moved out of. A person on the team would
ask on Slack. The agent will guess.

**A spec lives briefly, an ADR lives long.** A spec covers one task and becomes history once the PR
is merged. An ADR applies to every following task in its area. The simplest way to split it:

| Artifact    | Which question it answers          | How long it applies |
| ----------- | ---------------------------------- | ------------------- |
| `AGENTS.md` | How do we work in this repository? | All the time        |
| ADR         | Why this way? What are the limits? | Until superseded    |
| Spec        | What do we build in this task?     | Until the PR merges |
| Tests       | Does it work?                      | As long as the code |

**Review at scale.** With dozens of agent PRs a day nobody remembers every decision. A reviewer agent,
however, can get the accepted ADRs and check every diff against them. The human reviewer then gets
something concrete: "this PR breaks ADR-0012".

**Decisions are a good place for the human in the loop.** In a "dim factory" you have to decide where
people enter the process. Reading every diff doesn't scale. Accepting architecture decisions scales
much better, because there are a few of them a month, not dozens a day.

{% include figure.liquid path="assets/img/posts/ai-software-factories/adr-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: without an ADR the robot wants to turn amounts into floats; with an ADR it reads decision ADR-0012 and understands why the code looks the way it does" zoomable=true %}

### A sample ADR

Nygard's format (context, decision, consequences) is all you need. Here is an example that shows
well why an agent needs such a document (I wrote about floating-point numbers
[in a separate post](/blog/2025/Floats-and-mystery-of-zero/)):

```markdown
# 12. Monetary amounts as Money in minor units

- Status: Accepted
- Date: 2026-10-14
- Supersedes: ADR-0004

## Context

Amounts in the code were stored as float in some places, as string or DECIMAL in others.
Accounting reported 1-cent discrepancies when summing VAT on invoices.
The cause was float rounding errors.

## Decision

All amounts in the domain and in the database are stored as integers in minor units (cents),
and in the code as `Money` objects from the `moneyphp/money` library.
VAT is rounded per invoice line, using HALF_UP.

## Consequences

- (+) No more rounding errors when summing.
- (−) Existing columns need to be migrated (separate tasks).
- We never use float for amounts, including in tests.
- Formatting for display ("1,234.56 PLN") happens only in the presentation layer:
  Twig templates, CSV and PDF exports.
```

The last section is the most valuable one for the agent. Consequences written as concrete, checkable
rules ("we never use float for amounts") are something the agent follows and can verify in review.
Consequences like "this will improve code quality" tell it nothing.

### ADRs in the factory workflow

This is what a loop where ADRs actually do work can look like:

1. **`AGENTS.md` points to the ADRs.** The agent knows where to find them and that accepted decisions
   must not be broken without a new ADR.
2. **The spec links related decisions.** A "Related decisions: ADR-0012" section saves the agent a search
   and lowers the risk of it missing something important.
3. **The agent doesn't make decisions silently.** If a task needs a new decision (a new dependency,
   a new pattern, a schema change), the agent stops and writes a **draft ADR** with status `Proposed`
   and the options it considered. Writing such drafts is, by the way, something models are genuinely good at.
4. **A human sets the `Accepted` status.** It's the one rule not worth automating.
5. **A reviewer agent checks compliance.** In CI or locally, before the human review:

```bash
git diff origin/master...HEAD > pr.diff
claude -p "Read the ADRs with status Accepted in docs/adr/ and the diff in pr.diff. \
List every place where the change breaks or works around an accepted decision \
(ADR number, file, line, reasoning). If the change needs a new decision, \
propose a draft ADR with status Proposed. If there are no violations, reply only: OK."
```

6. **Changing a decision means a new ADR.** The old one becomes `Superseded`, and on the next task
   the agent already reads the current version.

### Pitfalls

- **An outdated ADR is worse than no ADR.** A person knows that "nobody follows that one anymore".
  The agent will follow it to the letter. Statuses have to reflect reality.
- **The ADR as an essay.** Five pages of context won't be read by a person, or (carefully) by an agent.
  One decision, one page, concrete consequences.
- **Too many ADRs in the context.** With dozens of decisions keep an index
  (`docs/adr/README.md` with number, title, status and area) and have the agent read only the ones
  that concern the module being changed.
- **An agent accepting its own decisions.** If the agent can flip `Proposed` to `Accepted` by itself,
  ADRs stop being a control and become a diary. Enforce it with a `CODEOWNERS` rule for `docs/adr/`.

### Tools

A plain folder of Markdown files is enough, but some tools help:

- [adr-tools](https://github.com/npryce/adr-tools): shell scripts, `adr init docs/adr`,
  `adr new "Decision title"`, `adr new -s 4 "New decision"` (supersedes ADR-0004),
- [MADR](https://adr.github.io/madr/): a richer template with a section for considered options
  and their pros and cons,
- [Log4brains](https://github.com/thomvaill/log4brains): generates a browsable site from ADRs,
- [adr.github.io](https://adr.github.io/): a collection of templates, tools and material about ADRs.

## How to build a small factory yourself

You don't need an enterprise platform to try it. Below is a minimal version for a single repository
that you can set up in an afternoon. The examples use Claude Code, but the same pattern works
with Codex or other CLI agents.

### Step 1: the work instruction (`AGENTS.md`)

The agent starts every session with no memory, so it has to read somewhere how to work with the project.
Keep it short and concrete:

```markdown
# AGENTS.md

## Build & test

- Install: `composer install`
- Tests: `vendor/bin/phpunit`
- Static analysis: `vendor/bin/phpstan analyse --level=8`

## Rules

- Every change needs a test. Do not delete or disable existing tests.
- Do not modify files in `migrations/` unless explicitly asked.
- Commit messages in English, imperative mood ("Add ...", "Fix ...").

## Architecture

- Architecture decisions live in `docs/adr/` (index: `docs/adr/README.md`).
- Before changing a module, read the Accepted ADRs that concern it.
- Do not break an accepted decision. If the task requires it, stop
  and write a draft ADR with status Proposed. Never set the status to Accepted.

## Definition of Done

Tests and PHPStan pass locally; the PR description says what, why and how it was verified.
```

The most common mistake is writing an essay here. What counts are commands that can be run
and prohibitions that guard against typical damage.

### Step 2: a decision log (`docs/adr/`)

Create the ADR folder and record the decisions an agent is most likely to "fix":
the database choice, how amounts are stored, the module split, error handling rules.
You don't have to reconstruct the whole project history. Five well-written ADRs are worth more
than fifty sloppy ones.

```bash
adr init docs/adr
adr new "Monetary amounts as Money in minor units"
```

Format, details and an example are [above](#adrs-the-factorys-memory-of-decisions).

### Step 3: a spec instead of a prompt

Instead of "add a CSV export", write the task down in the repository, e.g. `specs/042-csv-export.md`:

```markdown
# Export orders to CSV

## Goal

Accounting needs a monthly order export without copying data from the admin panel by hand.

## Acceptance criteria

- [ ] `GET /admin/orders/export?month=2026-11` returns a CSV file (UTF-8 with BOM).
- [ ] Columns: number, date, customer, net amount, VAT, gross amount.
- [ ] Access only for `ROLE_ACCOUNTING`; others get 403.
- [ ] A month with no orders returns a file with just the header.

## Related decisions

- ADR-0012: amounts as `Money` in minor units, formatting only in the export.

## Out of scope

Formats other than CSV, filtering by customer.
```

The acceptance criteria are a checklist for both the agent and the reviewer.
The "related decisions" section points the agent to the right ADRs, and "out of scope" protects you from an agent that rewrites half the module "while it's at it".

### Step 4: parallel workstations (`git worktree`)

Each agent gets its own working directory on its own branch. Worktrees share git history,
so they are lightweight and you don't need to clone the repository several times:

```bash
git worktree add ../shop-042 -b feature/042-csv-export
git worktree add ../shop-043 -b feature/043-invoice-pdf
git worktree list
```

After the branch is merged, clean up: `git worktree remove ../shop-042`.

### Step 5: a non-interactive agent

A CLI agent can run "headless", without a conversation, with just a task to do.
A simple script that starts one agent per spec:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# Usage: ./factory.sh specs/042-csv-export.md specs/043-invoice-pdf.md
for spec in "$@"; do
  name=$(basename "$spec" .md)
  dir="../shop-$name"
  log="$PWD/agent-$name.log"   # log outside the worktree so it doesn't end up in a commit

  git worktree add "$dir" -b "agent/$name"

  (
    cd "$dir"
    claude -p "Implement the spec in $spec following AGENTS.md \
and the accepted ADRs in docs/adr/. When tests and PHPStan pass, commit and say in your summary \
which acceptance criteria you met and how you verified them." \
      > "$log" 2>&1
  ) &
done

wait
echo "Done. Check the agent-*.log files and the agent/* branches."
```

Before running something like this, decide on the agent's permissions: which commands it may run
without asking (in Claude Code that's `--allowedTools` or `.claude/settings.json`), which directories
it may write to, and ideally run it in a container without production secrets.
A non-interactive agent has no one to ask whether it may delete something.

### Step 6: quality gates in CI

This is the most important step and the one teams skip most often.
The agent _claims_ the tests pass. CI _checks_ it. A minimal set of gates on every PR,
no matter who wrote it:

- tests and static analysis,
- a check that no tests were removed and coverage didn't drop,
- a secret and dependency scanner,
- automatic review by a model (as the first filter, not the last),
- a compliance check against accepted ADRs (the reviewer agent from the ADR section),
- a `CODEOWNERS` rule for sensitive directories (including `docs/adr/`) that forces a human approval.

Once this works, you can raise the level of autonomy gradually: first the agent does dependency
updates and linter fixes, then small features from specs, and only later bigger tasks.

### Step 7: measure before you declare victory

Before telling your team that "AI made us three times faster", collect for a few weeks:

- time from PR open to merge (separately for agents and humans),
- the share of agent PRs that were rejected or needed fixes,
- the number of incidents and rollbacks,
- token cost per merged PR.

If agent PRs grow, but the review queue and the number of fixes grow just as fast,
the factory mostly produces work for humans.

## What changes in a developer's job?

The most repeated claim of 2026: developers move from writing code towards
**defining intent and verifying results**. In practice that means more time spent on:

- breaking a problem into tasks that can be described and checked unambiguously,
- writing specs and acceptance criteria,
- making architecture decisions and recording them in ADRs,
- designing tests and test environments you can trust,
- reading diffs and assessing risk,
- maintaining the "factory": instructions, permissions, pipelines.

There is a dark side too. Research from 2026 (e.g. [_(Im)Paired Programming_](https://arxiv.org/abs/2607.26375))
suggests that heavy use of agents can weaken the understanding of code among the people who maintain it.
Code nobody understands is a debt someone will pay one day, usually at 3 a.m. during an incident.
That's why even in a highly automated team it is worth having someone who really knows the key modules.

## Where to start reading

- Dan Shapiro, [_The Five Levels_](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/):
  a short text that gives you a shared vocabulary for talking about autonomy.
- StrongDM, [_Software Factories And The Agentic Moment_](https://factory.strongdm.ai/):
  the most radical description of a working factory, with scenarios and digital twins.
- [awesome-software-factories](https://github.com/varun1505/awesome-software-factories):
  a catalog of open-source tools, field reports and essays.
- Latent Space, [_Top 5 AI Software Development Trends of 2026_](https://latent.space/p/top-5-ai-dev-trends-2026/):
  a year-end roundup with lots of data (remember it's second-hand).
- [GitHub Spec Kit](https://github.com/github/spec-kit): a practical start with spec-driven development.
- Michael Nygard, [_Documenting Architecture Decisions_](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions):
  the post that started ADRs. Short and still relevant.
- [DORA](https://dora.dev/) and [METR](https://metr.org/): independent research worth reading
  as a counterweight to marketing material.

## Summary

1. **A software factory is a process, not a tool.** One agent in a terminal is just a workstation.
2. **Most teams are at level 2–3** on Shapiro's scale. The "dark factory" is still an experiment.
3. **Verification is the bottleneck**, not code generation. Invest in tests, CI and review.
4. **The spec is the new prompt.** Acceptance criteria and an "out of scope" section make a huge difference.
5. **ADRs are the factory's memory.** The agent sees the code, but not _why_ it looks the way it does.
   Short, up-to-date ADRs with concrete consequences, and the `Accepted` status always set by a human.
6. **`AGENTS.md`, ADRs, worktrees, headless mode and CI gates** are enough to build a small factory.
7. **Isolate agents** and give them minimal permissions. An unsupervised agent is also a potential attack vector.
8. **Measure your own data** instead of trusting the "3–5×" from marketing material.
