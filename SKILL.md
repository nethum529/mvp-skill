---
name: mvp
description: Use when the user invokes /mvp or $mvp, or asks what the minimum viable product is - defining the smallest shippable version, cutting scope to launch faster, "what do we actually need for v1", or turning MVP scoping into a roadmap of tickets.
---

# MVP

Fan-out research that determines a product's minimum viable product, from the current repo or from a conversation, and delivers it as professionally structured, dependency-labeled build tickets plus an explicit cut list.
Works on claude and codex; the fleet is built from whichever harness it runs in.

## Step 0: detect the harness

Determine the harness you are running in before anything else:

- You have the claude Agent tool (subagents with `model: sonnet/opus/haiku`): you are in claude code.
- You are a codex session (skills invoked as `$mvp`, subwork spawned via `codex exec`): you are in codex.
- Anything else, or any doubt: ask the user which harness this is; never guess.

Detection is about THIS session only.
A claude session that can shell out to the codex CLI is still a claude session.

## Step 1: the gate (always runs)

Invocation args are optional natural language; parse them for four things: total subagent count, per-model split, output style, and launch bar.
"8 total, 6 sonnet + 2 opus, github issues, aiming for a pilot customer" is a complete spec.
Invocation prose counts as args: "run it autonomously" pre-answers question 1.
Validate models (below) BEFORE asking any remaining gate question; a doomed run should fail fast, not collect answers first.

**Frontload everything: the gate is the ONLY point where the user is asked anything.**
Batch every question into ONE AskUserQuestion call (a second round only if an answer forces a follow-up, asked immediately, still at the gate).
After the gate closes, run to completion with zero mid-run or post-run questions; the user may walk away at gate-close and return to a finished deliverable.

Always run AskUserQuestion first:

1. **Autonomous or specify?**
   Autonomous fills every unanswered slot with the defaults below; specify collects fleet count, model split, and output style.
2. **Launch bar** (always ask unless given): what does viable mean for this run - demoable prototype, first paying user, pilot with a design partner, or public launch.
   The entire MVP cut calibrates to this answer.
3. **Output style** (if not already given): markdown ticket file, or numbered GitHub issues; free-text styles are honored.
   When issues are chosen, this same question collects the creation authorization UPFRONT: "authorize creating the issues on <repo> at the end of the run?"; yes means they are created at completion with no preview stop, no means the run writes the full ticket list to the md file only.
4. **Output location** (always ask): where the md file (or the companion rationale md for issues) should be written.
   When the location is inside a git repo, the file is gitignored by default (add it to `.git/info/exclude` so the repo stays clean); offer the option to track it instead, and only then leave it out of the ignore rules.

| Harness | Default fleet |
|---|---|
| claude | 4 sonnet researchers + 2 opus critics + 2 sonnet scopers + 1 sonnet reviewer |
| codex | 4 gpt-5.6-terra medium researchers + 2 gpt-5.6-sol medium critics + 2 terra-medium scopers + 1 terra-medium reviewer |

Launch bar and output location have no defaults; they are asked even in autonomous mode.
In a custom split, the stronger model(s) take the critic role and the rest research; when strength is unclear, ask.
Escape-hatch gpt legs run as `codex exec` children shelled out from the claude session.

**Model validation (hard):**
Every named model must be reachable from this harness: claude models in claude, codex models in codex.
One escape hatch: in claude, gpt models are allowed when the codex CLI is installed (verify with `command -v codex`; if the check itself cannot run, treat codex as not installed).
A model that is neither native nor escape-hatch reachable (GLM 5.2, gemini, anything unknown) is an error: report it as an inaccessible model and stop.
Never silently substitute a different model, and never auto-correct a suspected typo; report it and let the user re-pick.

## Step 2: ground in the product and classify the case

In a repo: read it until you can state what the product is, who it serves, what exists today, and how mature it is (README, docs, manifests, main modules; codegraph where indexed).
Then classify which case this run is:

- **Define**: the repo is early or design-stage (docs, scaffolding, little working product); the job is deriving the minimum feature set to build first.
- **Cut**: the repo has a built-up product; the job is separating the launchable core from deferrable scope.

State the classification and the evidence for it in the output; a wrong case read inverts the whole deliverable.

Not in a repo: do not continue on guesses.
Ask whether there is a repo to point at; if not, interview the user with AskUserQuestion rounds (product, target user, problem, what exists today, launch goal, constraints) until the research brief is answerable, then proceed - this interview happens at the gate, before it closes.
Answerable means you could write every researcher prompt without inventing a fact about the product; when that test passes, stop interviewing.

Either way, write a one-paragraph product brief including the launch bar and the define/cut classification; every researcher prompt embeds it.

## Step 2b: grounding stage (repo runs only)

Before any research, spawn 2 cheap native scoper agents (claude: sonnet; codex: terra medium) to build the **repo-state map**, read-only:

- **Scoper A - product surface**: every user-facing capability, classified absent / present-but-unverified / present-and-working / present-but-disabled (find the flags and dead switches).
- **Scoper B - plumbing**: data stores and their boundaries, auth/sync reality, config flags, external dependencies, what state a working demo/launch actually depends on.

Merge their returns into one repo-state map artifact.
The map is embedded in every researcher, critic, and reviewer prompt; it is the ground truth every ticket is judged against.
No-repo runs skip this stage; the interview answers stand in for the map.

## Step 3: research fan-out

Spawn the researcher fleet concurrently, each with the product brief plus the repo-state map plus one distinct angle:

1. Category table-stakes: what users of this product category treat as the non-negotiable minimum.
2. Competitor MVPs and launch histories: what comparable products shipped first and what they deferred.
3. Repo coverage: what the current repo already provides toward the launch bar, and its real state.
4. Fastest-path risks: dependencies, integrations, and hidden work that decide the critical path to the launch bar.

With more than 4 researchers, split angles finer (pricing/packaging minimums, onboarding friction, compliance table-stakes) rather than duplicating.
Mechanics: in claude, Agent tool subagents at the chosen models with web access; in codex, concurrent `codex exec` children at the chosen model/effort.
Each researcher returns findings with sources.

**Evidence standard (researchers told, critics enforce):**

- Every external claim carries: exact URL, access date, the observed fact, and what it supports; these rows become the run's evidence table.
- OSS or competitor references must show real adoption and maintenance; dead, toy, or vibe-coded demo repos are excluded.
- Claims must trace to primary sources: docs, changelogs, pricing pages, launch posts, real user complaints; SEO listicles and AI content farms are never sources.
- Unsourced superlatives ("#1 gap", "most-requested", "nothing comparable") are banned; state the sourced fact or drop the claim.

## Step 4: critique and synthesize

The 2 stronger critics get all researcher output, the product brief, and the repo-state map.
They adversarially stress-test it: kill low-quality sources and unsupported claims, attack scope creep ("is this truly needed for the launch bar?") and false cuts ("does removing this make it non-viable?").
They also run the **contradiction pass**: trace every planned ticket through the map and the deferred list, and kill or rewrite anything that contradicts the map, another ticket, or a deferred claim (e.g. a ticket exercising a code path the map shows disabled, or a "live" beat relying on something the cut list defers).
Critics may send the researchers back for named gaps exactly ONCE; after that bounded round, synthesis proceeds with what exists, and any ticket still resting on an unresolved gap is marked low-confidence in the deliverable rather than silently shipped.
If critics come to doubt a gate answer itself (e.g. the launch bar looks wrong for the product), they NEVER reopen the gate; they proceed with the stated answer and record the doubt as a flagged finding in the rationale md.
Then they synthesize the MVP: the smallest coherent product that clears the stated launch bar, grounded in the surviving evidence.

## Step 4b: self-QA gate

Quality is enforced in three layers, all internal (the user is never asked):

1. **Deterministic lint (run it yourself, no agent)**: before any review, mechanically check every drafted ticket - all contract fields present and in order, 3-7 AC, no implementation vocabulary (framework/library/file/class names, "implement/refactor/migrate <tech>"), `Serves` matches the epic the ticket is numbered under, every `Depends on` target exists and the graph is acyclic, every reference resolves to an evidence row.
   Fix lint failures directly; they are structural, not judgment calls.
2. **Per-ticket review**: spawn 1 reviewer agent (claude: sonnet; codex: terra medium) with the ticket set, the contract, the repo-state map, and the evidence table; it returns a pass/fail verdict PER TICKET with named findings (delta correct against the map, AC observable and approach-free, serves a real launch-bar beat, evidence actually supports the claims).
3. **Per-ticket fix loops on the cheap tier**: each failing ticket gets its own fix agent (claude: sonnet; codex: terra medium - never the critic tier), running in parallel, at most 2 fix-and-re-review rounds per ticket; a ticket still failing after that is delivered with its findings listed unresolved in the rationale md.

The reviewer's per-ticket verdicts are recorded in the rationale md.

## Step 5: deliver

### Ticket contract (both formats)

Every ticket has these fields, in order:

- **Title**: imperative and scoped (`1.2: Author the fixture to exercise every demo beat`).
- **Context**: 2-4 sentences on why this exists now, citing evidence rows (`[E1]`).
- **User story**: "As a <user>, I want <capability>, so that <value>" - the need, never the solution.
- **In scope / out of scope**: explicit bullets; the creep guard.
- **Acceptance criteria**: 3-7 observable outcomes, marked revisable with this exact note: *(revisable against the user story; flag conflicts, don't build to a wrong criterion)* - intent is the durable anchor, AC the hypothesis.
- **Depends on**: uniform field name, edges derived from every prerequisite named in the AC, checked acyclic before delivery.
- **Serves**: which launch-bar beat this ticket exists for; a ticket serving nothing is cut.
- **Delta**: the grounding verdict - build (absent) or verify (present but unproven); a present-and-working capability gets NO ticket.
- **References**: pointers into the evidence table.
- **Footer line**, verbatim on every ticket: *Before building: validate the AC against current reality; conflicts go back to the ticket, don't build to a wrong criterion.*

A gold-standard example ticket lives at `references/gold-ticket.md` in this skill's directory; read it before drafting the first ticket and match its shape.

Rules:

- No implementation talk anywhere: no approach, no file names, no code changes; detail lives in context, scope, and AC.
- Artifact-type discipline: checklist, runbook, and repo-cleanup items are folded into a single runbook ticket or dropped; they are never standalone tickets.
- Numbering is `epic.ticket`: majors are MVP themes, minors are tickets within them; order roughly satisfies the dependency graph.
- Count is whatever the launch bar honestly requires; never pad.
- **Deferred section (required)**: an explicit "not in the MVP" list with a one-line reason per item; the cut list is half the value of the deliverable.

### Markdown format

One file at the chosen location: the launch bar and define/cut classification up top, a high-level MVP overview, then epics with their tickets in the contract format, the deferred section, the evidence table, and the self-QA verdict.

### GitHub issues format

1. Creation authorization was collected at the gate; there is NO preview stop and no end-of-run question.
2. If authorized: create the MVP issues on the current repo (gh-axi where available, else `gh issue create`), numbering in titles (`1.2: <title>`), full contract fields in bodies; deferred items are NOT created as issues.
3. If not authorized: write the full ticket list plus deferred section to the md file instead, creating nothing on GitHub.
4. Either way, also write the companion md at the chosen location: the launch bar, why these tickets, the deferred list with reasons, the evidence table, and the self-QA verdict.

Never create issues without the gate authorization; autonomous covers fleet defaults, not outward-facing writes.

## Hard rules

1. The gate always runs before any research.
2. Inaccessible model named = stop with an error; no substitution, no "closest match".
3. No repo and no product interview = no research.
4. GitHub issues require the gate's upfront authorization; no authorization, no issues.
   The gate is also the last question: after it closes, nothing may stop the run to ask the user anything.
5. The critics' quality bar is not optional; a finding without a surviving source does not reach the MVP.
6. Every ticket must be justified against the stated launch bar; "nice for launch" is not "needed for launch".
7. The grounding stage and the self-QA gate are never skipped on a repo run, and every ticket carries a delta judged against the map.

| Excuse | Reality |
|---|---|
| "GLM isn't here, opus is close enough" | Substitution violates the user's spec; error out and let them re-pick. |
| "The listicle summarizes the category fast" | Content farms poison the scope; trace to primary sources or drop it. |
| "Autonomous mode, so just open the issues" | Issue creation needs the gate's explicit upfront authorization, not autonomy. |
| "I should double-check this list with the user first" | The gate was the last question; deliver, don't interrupt. |
| "The repo is obvious, skip the scopers" | Grounding failures are the top defect class; the map is two cheap agents. |
| "This feature is small, keep it in the MVP" | Small still costs launch time; justify it against the launch bar or defer it. |
| "The feature exists, but a build ticket is safer" | Present-and-working gets no ticket; present-unverified gets a verify ticket. |
