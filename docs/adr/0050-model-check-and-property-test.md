# 0050 Model-check every durability protocol with TLC, and property-test the code against the same properties

- Status: Proposed
- Date: 2026-12-14
- Related: invariants 1-9 (AGENTS.md), NFR-5, ADR 0011, ADR 0043, ADR 0044, ADR 0045, ADR 0047, kairo#192, kairo#193, kairo#194

## Context

KairoCode's promise is that it "does not break when it crashes, waits, or runs side by side". What breaks that promise is an order of steps: two processes, a crash between two writes, a sweep that runs between a read and a record. Example-based tests reach only the orders someone thought of.

Two recent cases show the gap:

- **The retention sweep (ADR 0045).** A TLA+ model checked with TLC (the `verify-message-retention` skill) found two ways a fork could lose messages (F1 and F2, fixed with `forkMu`). No test had found them.
- **kairo v0.6.0.** Three tests failed: kairo recovers a lost unprotected step twice (kairo#192), and drives a child its parent's replay never reached (kairo#193). Crash tests found these, but only because they happened to hit the order. One of the two bugs was already in v0.5.1, and no test reached it.

Today formal checking is one model, run by hand when its skill is remembered. It is not in `scripts/check.sh` or CI. There are no property-based tests.

## Decision

Every durability protocol has a TLA+ model that TLC checks. The code that implements the protocol is tested against the model's properties with property-based tests. Both run in `scripts/check.sh` and in CI, and a change that touches the covered code cannot pass the check until the model is updated.

### 1. What counts as a protocol, and where the models live

A durability protocol is code where the order of steps, crashes or concurrent processes decide whether something is lost or happens twice.

- `formal/README.md` lists them. Each row has the protocol, its ADR, its model, and its state: modelled, or not yet modelled.
- Each model is in `formal/<Name>/`:
  - `<Name>.tla`, the model;
  - `ci.cfg`, small bounds that check in seconds;
  - `full.cfg`, the bounds that give confidence, in minutes;
  - `covers`, the Go declarations the model describes, one per line (`internal/runtime/sweep.go sweepRoots`), each with the hash of its source.
- The models are in the repository, not inside a skill, so any agent or person runs them the same way.
- `MessageRetention` moves here from `.claude/skills/verify-message-retention/`.

### 2. `scripts/formal.sh`

| Command | What it does |
|---|---|
| `formal.sh check [Name] [-full]` | Runs TLC on one model, or on all of them, at `ci.cfg` (or `full.cfg`). |
| `formal.sh stale` | Fails if a declaration in any `covers` has changed since its hash was written, and names the model and the declaration. |
| `formal.sh sync <Name>` | Runs TLC at `full.cfg`. Only when it passes, writes the declarations' new hashes into `covers`. |

- The hash is SHA-256 of the declaration as gofmt prints it (a small Go program, `scripts/formalsum`, using go/ast). Changing a comment elsewhere in the file does not mark the model stale; changing the function does.
- TLC is the pinned `tla2tools.jar` v1.7.4, checked by its SHA-256 and cached in `${XDG_CACHE_HOME:-~/.cache}/kairo-tla/` (the same place as now). Java 11 or later runs it; with no Java, it uses the pinned JRE image through Docker, as `check.sh` of the skill does now.

### 3. In `scripts/check.sh` and CI

- A new step, `== formal`, runs after `adr`. It runs `formal.sh stale`, then `formal.sh check` (every model at `ci.cfg`).
- `--quick` (the hooks) runs only `formal.sh stale`.
- With neither Java nor Docker, the step stops with exit 3, as `== env` does: it says what is missing and does not count as a pass.
- CI installs Java (`actions/setup-java`, Temurin 21) and caches the jar. The weekly run also runs every model at `full.cfg`.

### 4. Property-based tests in Go: `pgregory.net/rapid`

`pgregory.net/rapid` is added as a test-only dependency. It has no dependencies of its own, it shrinks a failing case to a small one, and it can test a state machine.

- **A state machine per model.** For each modelled protocol there is a test named `TestProp<Name>` (for example in `internal/runtime/retention_prop_test.go`).
  - It drives the real code (the runtime with the fake provider, on a temporary SQLite database) through random sequences of the model's actions.
  - The sequences include restarts: close kairo and reopen it on the same database.
  - After each step it checks the model's invariants on the real store. For example, `NothingReachedIsLost` is checked against `kc_message`.
  - TLC shows that the design keeps the property; this test shows that the code does what the design says.
  - With `-short` it runs a few cases; the full check runs more, and `-rapid.checks` raises the number by hand.
- **kairo's promises.** `TestPropKairo...` checks, against the real SDK, the promises of kairo that the models assume:
  - a lost unprotected attempt runs once more, after its backoff;
  - a child is recovered only when its parent's replay reaches it;
  - a real step whose outcome is unknown is blocked, not run again.

  These would have caught kairo#192 and kairo#193 when kairo was upgraded, rather than by chance.
- **Laws of pure functions.** A function with a law gets a rapid property beside its example tests. Laws are, for example:
  - a path never resolves outside the working directory;
  - a message's hash is the same after a round trip;
  - the flow chart of a script parses back;
  - the JSON events decode to what was encoded;
  - permission rules match the same way.
- A failing case found by rapid is kept as an ordinary test (or in rapid's `testdata/rapid/` failure file) once it is fixed.

### 5. The rule for changes (AGENTS.md, skills, durability-reviewer)

- **A new protocol.** The ADR that adds it includes its model, and TLC passes before the implementation starts. The state machine test is part of the implementation's acceptance tests.
- **A change to covered code.** The same change updates the model, runs `formal.sh sync`, and updates the state machine test. `formal.sh stale` in the check enforces the first two.
- **A change to a protocol not yet modelled.** Its model is written first. The durability-reviewer checks this; it cannot be checked mechanically.
- **A bug in a protocol.** It is reproduced as a counterexample in the model (or by a rapid case) before it is fixed.
- **A model is never loosened to pass.** The rule for test expectations already says this, and it applies to models and properties too. A counterexample that seems to be a modelling mistake is shown to the user.
- **Updating kairo.** Moving to a new kairo version runs `TestPropKairo...` with more cases.

These skills are changed to say this:
- `/milestone`, `/workflow-change`, `/tool-change` and `/verify`;
- `verify-message-retention`, which becomes a general `/formal` skill: how to write a model, map it to code, and read a counterexample;
- `durability-reviewer`.

### 6. The first milestone: M24, before M21

1. `formal/`, `scripts/formal.sh`, `scripts/formalsum`, the `== formal` step, and CI.
2. `MessageRetention` moved, with `TestPropMessageRetention`.
3. `TestPropKairo...` for the promises above. On v0.5.1 they pass. On v0.6.0 they fail until kairo#192 and kairo#193 are fixed.
4. New models with their state machines:
   - **Intake and events (ADR 0047).** One item per key; an event is never lost before the run waiting for it takes it.
   - **A turn's messages and cancelling (ADR 0011).** `Send`, `tell` and `kc_told`; a message reaches its turn once.
   - **A line's queue (ADR 0044).** Never more than the limit in progress, and a queued item starts when a place frees.
5. Properties for the pure functions listed in 4, as `formal/README.md`'s first list.

The other protocols are listed as not yet modelled, and get their models when their code is next changed (rule 5).

## Consequences

- **Enforcement.**
  - `formal.sh stale` runs in `check.sh` and in the hooks' `--quick`, so a change to covered code cannot pass until its model is synced.
  - `formal.sh check` runs in `check.sh` and CI, and `TestProp...` runs with the other tests.
  - The durability-reviewer checks that a new or unmodelled protocol has its model.
- **Costs.**
  - The check needs Java or Docker. TLC at `ci.cfg` adds seconds per model. Rapid's state machines add seconds to tens of seconds per protocol.
  - A change to a covered function takes the work of updating its model.
  - Downloading the jar the first time needs the network. After that, nothing does (invariant 9 holds for the tests).
- **Limits.**
  - A model describes the design and only within its bounds.
  - A state machine test covers the code, but only the sequences it generates.
  - Neither proves the code correct. Together they reach far more orders than example tests do.
  - Writing a model and mapping it to the code is the work of the change itself: `covers` names what to look at, but whether the model is faithful is checked by reading.

## Alternatives considered

- **Keep TLC in skills, run by hand.** This is how it is now, and it depends on someone remembering to run it. It did not reach kairo's recovery at all.
- **`testing/quick` from the standard library.** No dependency, but it does not shrink a failing case and has no state machines. Its package is frozen.
- **gopter.** It has state machines, but it is heavier and less maintained than rapid.
- **Hash whole files in `covers`.** Simpler, but any edit to a large file such as `send.go` would mark every model that touches it stale, and syncing would become routine rather than a check.
- **Run TLC at `full.cfg` in every check.** Minutes per model on every change. `full.cfg` runs at sync and weekly instead.
- **Check real runs' traces against the model (trace validation).** This ties the code to the model more tightly than a state machine test. It needs the runtime to log the model's actions. It can come later, per model, if the state machines miss something.
- **Quint or Apalache instead of TLC.** The existing model and kairo's own models use TLA+ with TLC, and TLC's bounded state search fits these protocols.
