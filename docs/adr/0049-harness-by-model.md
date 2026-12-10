# 0049 The harness by how the model does: a free hand first, workflows where it struggles

- Status: Accepted (2026-12-10)
- Date: 2026-12-10
- Related: requirements FR-3; design sections 2 and 6; ADRs 0003 (flows), 0020 (compacting the history), 0028 (commands in the background), 0039 (usage and limits), 0042 (checks decide done), 0043 (lines and items); invariants 2, 3, 4 and 5; Microsoft Research's Freehand ([paper](https://arxiv.org/abs/2612.02442), [code](https://github.com/microsoft/FreeHand))

## Context

**The user's direction (2026-12-10).** Take Microsoft's Freehand as the reference for KairoCode's overall design. With a weak model, workflows should make up for its weaknesses. With a strong model, workflows should make it stronger still.

**What Freehand found.** It is an agent harness that leaves the decisions to the model:

- a descriptive runtime prompt of about 200 words, with no rules;
- one `bash` tool, whose timeouts the model sets;
- a context the model edits itself, with no compaction at a fixed threshold;
- a meter after every turn: context size, tokens, cost and time.

Against the first-party harnesses (Codex, Claude Code, Gemini CLI) and OpenCode, it scored highest and cost least in all 11 settings with frontier models. Its average was 5.1 points higher, at 45% lower cost. With lower-tier models the order reverses: the first-party harnesses scored 5 to 7 points higher on Terminal-Bench 4. Its summary: "For weaker models these presets are a crutch; for frontier models they become a cage."

**What KairoCode does now.** It gives every model of the API engine the same harness:

- a short prompt, plus the rules on approvals;
- a tool suite of about twenty tools;
- automatic compaction at 80% of the context (ADR 0020).

The factory (lines, checks, people stations, intake) is a separate layer, used when a person or the model sends work down a line.

**What KairoCode keeps that Freehand does not.** Freehand has no sandbox and no approval: "you draw the boundary". KairoCode's reason to exist is that work survives crashes and nothing happens twice. That rests on:

- **effect types** (invariant 3). `edit` and `write` are idempotent and resume without asking. A command cut off by a crash asks a person whether it took effect (invariant 4).
- **recorded values** (invariant 2);
- **the history as a list of hashes** (invariant 5);
- **the sandbox and the approval rules**, which are the boundary a person draws.

## Decision

1. **Two harnesses, `free` and `guided`, chosen by how the model does, not by its name.**
   - **No table of strong models.** New models come every month, the same model has other names behind other providers and gateways, and its strength depends on the task and the effort it is run at. In Freehand's results, what separated the two harnesses was how a model did on the work, not what it was called.
   - **`free` by default**, for every model: nothing is decided for the model until it shows it needs help.
   - **`guided` when the record shows the model struggling** (decision 3). Each sign is read from recorded values only (invariant 2):
     - a station's or a turn's checks still failing after their rounds (ADR 0042);
     - a turn stopped at its step or time limit (ADR 0039);
     - a turn whose context would not fit even after the last-resort compaction.

     The next attempt at the work, or the next turn of the conversation, runs `guided`, and the conversation is told why. It goes back to `free` when the person asks (`/harness free`), or for a new conversation.
   - **The person decides it outright** with `agents.harness` in `kairocode.json`: `"auto"` (the default, above), `"free"` or `"guided"`, for every model or by model name. Someone working with a small local model, say, sets `guided` from the start.
   - `agent.load` decides each turn's harness, from the setting and the record of the conversation's earlier turns, and records it. A turn resumed after a change of settings keeps it (invariant 2).
   - CLI engines (Claude Code, codex, copilot) keep their own harnesses: this is for the engines whose loop is KairoCode's, the Claude API and OpenAI-compatible APIs.

2. **`free`: Freehand's rule, inside KairoCode's boundary.**
   - **The prompt** describes the runtime in about 200 words, with no rules on how to work. It covers:
     - the loop;
     - the tools;
     - the meter;
     - the editable context;
     - that work survives a crash;
     - that commands run in a sandbox under the person's approval rules.

     The project's `AGENTS.md` and the user's instructions are still given, since they are the person's. The approval wording (how to state a reason for the person) stays, because the person reads it.
   - **The tools:**
     - `bash`, whose timeout the model sets and which can run a command in the background (ADR 0028);
     - `edit` and `write`;
     - `context` (below);
     - `line` (decision 4).

     `edit` and `write` are kept beside `bash`, unlike Freehand, because they are idempotent: a file change cut off by a crash is made again, where one made through `bash` is real and asks a person. That is the one place where KairoCode's guarantee costs a tool. The rest of the suite (`read`, `grep`, `glob`, `fetch` and so on) is left to `bash`.
   - **The context is the model's.**
     - `context` lets the model drop messages from its history, or replace a run of them with what it writes.
     - The result is a new history: a new head of hashes, recorded by the action `history.edit`. Messages are never rewritten (invariant 5).
     - There is no automatic compaction. A last resort, as in Freehand, compacts only when the next call would not fit the model's window.
   - **The meter.** After each step, the model is given one line from the usage ledger (ADR 0039): the step, the context's size against the window, the tokens so far (with the cached share), the cost, and the time elapsed. The limits of ADR 0039 still stop a turn; the meter lets the model see them coming.
   - **No reminders, and no steering** decided for the model. Plan mode stays: it is the person's choice, not the harness's.

3. **`guided`: workflows that make up for where the model struggled.** Today's harness stays as it is: the prompt, the tool suite and automatic compaction. Lines and checks are added as its scaffolding:
   - **Checks gate the turn** (ADR 0042) whenever the project declares them. The agent is sent back with a check's output, up to its rounds.
   - **A request that changes files goes down the built-in line `guided`.** It has three stations: `plan` (an agent that reads only), `build` (gated by the project's checks), and `verify` (an agent that reads the diff against the plan, and sends back).

     Each station gets a small task and a short context, so the model works within what it does well. The line's stations and rounds are the project's to change, as for any line (ADR 0043).
   - **What was tried is carried over:** the work that struggled under `free` goes down `guided` with what the record says of it (the checks' output, where it stopped).

4. **Workflows make a strong model stronger, at its choice.**
   - In `free`, the factory is a capability, not a preset. The `line` tool sends work down a standard line or one the model puts together. The model can:
     - run work in parallel in worktrees;
     - have checks decide when something is done;
     - put a person at a station;
     - send a flow (ADR 0003) to do a long procedure that survives crashes.
   - Nothing sends it there: the harness decides nothing for the model. What a line adds is what a single loop cannot give: running for hours across crashes, nothing done twice, parallel worktrees, and a person's review where the project wants one.

5. **`kairocode bench` lets a person compare the two on their own work.**
   - It runs a small set of tasks, each with checks that decide done, with a model under both harnesses. It reports score, cost and time.
   - It is a tool for the person to choose `agents.harness` for a model, not a source of a table built into KairoCode.
   - Runs with real models cost money, so a person starts them.

6. **What does not change:** kairo's durability, the sandbox and the approval rules, the effect types (invariant 3), recorded values (invariant 2), the history as hashes (invariant 5), and the factory's lines, checks and intake.

**Where it shows:**

- `internal/runtime/agent.go`: `agentLoad`, the prompts by harness, the tool sets, the signs read from the record.
- `internal/workflows`:
  - `Agent.Harness`, recorded;
  - the meter line after a step;
  - `history.edit`, behind a new turn version, with the old one draining.
- `internal/tools/context.go`: the new tool, Idempotent.
- The built-in line `guided`, beside `improve` (ADR 0046).
- `kairocode.json`: `agents.harness`.

**Milestones:**

- **M21:** the harness setting, recorded; `free`'s prompt, tools and meter.
- **M22:** the model's own context (`context`, `history.edit`, the last-resort compaction).
- **M23:** `guided`'s scaffolding (the signs, the line `guided`, checks by default), `/harness`, and `kairocode bench`.

## Consequences

- Every model starts with a harness that decides nothing for it, which Freehand found pays off with frontier models. Where a model struggles, the record shows it, and it gets more help than today, from the same lines and checks that the factory already has.
- No list of models to keep current. A model that struggles at the start of every conversation pays for one attempt under `free` each time, until the person sets `guided` for it.
- The context the model edits is still a list of hashes. A turn resumed after a crash sees the history as it was recorded, with no edit lost or made twice.
- **Tests, added with the implementation:**
  - `TestHarnessRecorded`: the harness is decided once a turn; a turn resumed after the setting changed keeps it.
  - `TestGuidedAfterStruggle`: checks still failing after their rounds, a step limit, or a context that would not fit makes the next attempt `guided`, and the conversation is told; `/harness free` and a new conversation go back to `free`.
  - `TestFreeHarnessTools`: the prompt and the tool set of `free`.
  - `TestMeter`: the line after each step, from the ledger.
  - `TestContextEdit`: a new head; messages unchanged; with no edit, no compaction below the window.
  - `TestCrashContextEdit`: killed during `history.edit`, resumed once.
  - `TestGuidedLine`: a request goes down `guided`, with its checks.

## Alternatives considered

- **Freehand as it is: one `bash` tool, no sandbox, no approvals.** Every file change would be a real command, asked about after a crash. The person's boundary would be gone. Both are what KairoCode is for. Freehand itself says to draw the boundary outside it; KairoCode's sandbox and rules are that boundary.
- **One harness for every model.** Freehand's results show that the same presets help a weaker model and hold a frontier model back. Whichever single harness we chose, one side would lose.
- **Freehand as an engine of KairoCode** (`freehand acp`, as codex and copilot are, ADR 0014). It would bring Freehand's harness as it is. But its commands run outside KairoCode's sandbox and its effects outside kairo's record: a crash in the middle of one could not be told apart from one that ran. It may be worth offering later, behind the same warning as Freehand's own.
- **A table of frontier models in KairoCode** (the first draft of this ADR). It goes out of date with each new model, does not follow a model's other names behind gateways, and takes a model's name for how it does on the work. The user and I set it aside (2026-12-10).
- **Deciding the harness by the model's price or size.** These are proxies too.
