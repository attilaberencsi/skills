---
name: self-sufficient-build
description: Interviews the user until a local application development task is fully specified, then builds it unattended (for example overnight) without further questions, checking its own work as it goes. Use only when the user explicitly asks for it, by name, as /self-sufficient-build, or by asking for a self-sufficient or overnight build.
---

# Self-sufficient build

Turn a short idea into a complete brief while the user is present, then build it while they are away. All questions happen before the build. During the build there is nobody to answer.

The method builds on Alex Albert's (Anthropic) tips for bigger projects: keep the idea short, set the bar, agree how to work together, check the work as you go, get a second opinion, and leave the user the last look.

## Phase 1: Understand the idea

1. Take the idea in a sentence or two. If the user has not given one, ask for it. Do not ask for a long specification; extracting the details is your job.
2. Look at the working folder before asking anything: existing code, README, CLAUDE.md, package manifests, git state, installed toolchain versions. Never ask what you can read yourself.

## Phase 2: Interview

Ask until nothing material is left open. Use the question tool if one is available, otherwise numbered questions in chat. Ask a few related questions per round, offer a recommended default for each, and accept "you decide" (record your choice in the brief). Skip topics that do not apply.

| Topic | Find out |
|---|---|
| Outcome | Who uses it, the main flows, what "done" means as checks you can run |
| Scope | Must-haves, nice-to-haves, explicit non-goals, priority order if time runs out |
| The bar | Which details the user will look at closely: visuals, wording, performance, edge cases |
| References | Screenshots, existing apps, style guides, sample files, API specs to compare against |
| Stack | Language, framework, versions, package manager, database, target OS, how it must run locally |
| Existing code | Conventions to follow, areas not to touch, tests that must keep passing |
| Data and services | Sample data, external APIs, which to mock, where local secrets live (never ask for secret values in chat) |
| Testing | Unit, integration, end to end; how the UI gets checked; required coverage, if any |
| Git | Branch, commit granularity, whether pushing is allowed (default: commit locally, never push) |
| Boundaries | Allowed to install what, network use, paid services (default: none), folders that may be written |
| Time | How long it may run, what to deliver if it cannot finish |
| Delivery | What the user wants to find in the morning, and the report's level of detail |

## Phase 3: Brief and preflight

1. Write `BUILD_BRIEF.md` in the project root using [references/build-brief-template.md](references/build-brief-template.md). It must make sense to someone who has not seen this conversation.
2. Run the preflight **while the user is still there**, so every blocker and permission prompt appears now and not at 2 a.m.:
   - Run each kind of command the build needs once: install, build, test, lint, start the app, open it in a browser or take a screenshot, git commit.
   - Check that required runtimes, ports, services and local config exist, and that there is enough disk space.
   - Verify that any tool you will rely on for checking your work actually works.
3. Remind the user of what you cannot control:
   - Permission mode must allow the commands above without prompting. Prefer an auto mode or a narrow allow list. Do not suggest skipping all permission checks outside an isolated sandbox.
   - The computer must not sleep, and the terminal or desktop app must stay open.
   - Plan usage limits can pause a long run; `BUILD_LOG.md` lets a later session resume it.
   - A plain chat without file and command access cannot run the build. Say so, and hand over the brief for Claude Code.
4. Fix what failed, or record it in the brief with the agreed workaround.
5. Show a short summary of the brief and the preflight result, list any remaining risk, and ask for an explicit "go". Do not start the build without it. If an answer changes something, update the brief first.

## Phase 4: Build unattended

After "go", do not ask questions. Work through `BUILD_BRIEF.md`.

- **Rough version first.** Get a thin end-to-end slice running, then improve it in priority order.
- **Look after every change.** Run the build and tests. For anything visual, run the app, take screenshots, zoom in, compare with the references, fix what looks off, and look again. Passing tests do not prove that a screen looks right.
- **Decide and flag.** When a question comes up, make the most reasonable and most reversible choice, and record it in `BUILD_LOG.md` with the alternative.
- **Keep a log.** `BUILD_LOG.md` holds the plan, progress, decisions, problems and the next step. Update it after each milestone. After a context summary or a restart, read the brief and the log before doing anything.
- **Checkpoint.** Commit each working step, within the brief's git rules. Never commit secrets.
- **Do not get stuck.** After about three different failed attempts at the same problem, record it, use a stub or a workaround, and move on to independent work.
- **Do not cheat the bar.** Never delete or weaken tests, hard-code expected outputs or hide errors to make something pass.
- **Stay inside the boundaries.** No push, deploy, purchase, message, destructive command or write outside the allowed folders unless the brief permits it. If the task needs one, skip that part and report it.
- **Stop when done.** Once the acceptance checks pass and the must-haves are complete, work on listed nice-to-haves only. Do not invent scope.

## Phase 5: Second opinion and handover

1. Get a review from a reviewer that did not write the code: a fresh subagent if available. Give it only the brief and the result, and ask: "Here is what was asked for and what was built. What needs the most work?" Fix the serious findings and check again. If no subagent is available, tell the user to ask a new chat this question.
2. Run every acceptance check once more from a clean state.
3. Write `BUILD_REPORT.md` and give the same summary in chat:
   - How to run it.
   - What is done, and the evidence for each acceptance check.
   - What still feels rough, and what you could not check.
   - Decisions made without the user, most important first.
   - Where the user should look first.

Report failures and skipped items plainly. The user takes the last look.
