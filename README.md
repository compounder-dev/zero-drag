# Zero Drag

**How much of the frontier reaches your user?**

Every new model arrives at the front door of a system built around the limitations of the last one.

Instructions accumulate. Agents acquire managers. Skills pile up. Workflows become permanent. The model gets twice as smart and twice as fast. The user keeps waiting.

Zero Drag is a discipline for building environments, agent swarms, and products that get out of the way as intelligence improves.

> **Accumulate evidence faster than you accumulate instructions.**

---

## Three things live around every model

| Layer | What it is | As models improve |
| --- | --- | --- |
| **Invariants** | What must stay true: safety, authority, billing, compatibility, user intent. | **Cast them** in code and boundaries—never in prose. |
| **Instruments** | What lets intelligence see, act, and verify: fast builds, simulators, traces, live checks. | **Compound them** so every turn gets closer to ground truth. |
| **Choreography** | How you tell the model to think: skills, planners, personas, mandatory rituals. | **Make it fight for survival** on every new checkpoint. |

Every recurring instruction in a prompt is a clue about a missing instrument in the environment.

---

## Six principles

### 01 · Give It the Land
State the real user outcome, cast the hard invariants, grant the widest safe authority, and leave the route open. Every thousand lines of hand-tuned scaffolding is a plaster cast molded to yesterday's model—and a ceiling on tomorrow's.

### 02 · Make Reality Cheap
Shorten the distance between a hypothesis and the evidence that can destroy it. Real compilers, fast caches, deterministic simulation, reversible environments, and verification at live production boundaries beat mocked wins and self-reported progress every time.

### 03 · Race the Bare Model
You do not run everything twice in daily work. **Once per new checkpoint**, take a handful of real tasks and race your full setup against the bare model holding only the objective, invariants, and instruments. Delete whatever no longer beats its own absence. One small race every quarter cuts token burn, latency, and complexity on every run that follows.

### 04 · Scale the Swarm, Not the Bureaucracy
Long solo runs lock into local minima; well-structured swarms scale superlinearly. Run fleets, evolutionary islands, clean-context relays that wipe stale transcripts and inherit only the best working artifact, unbriefed challengers that attack from first principles, and jigsaw groups that compose verified pieces into a whole. Never cap parallelism—kill coordination drag. Synchronize agents through commits, benchmarks, and immutable evaluators, never managers and prose status meetings.

### 05 · Invent Away the Work
When the same friction keeps returning on the hundredth run, stop patching around it and question the primitive beneath it. Sometimes the right move is deleting six services; sometimes it's inventing the database or runtime primitive that erases an entire category of work for every future model and user.

### 06 · Earn the Hundredth Use
Measure every surface—API, MCP, inference gateway, engine, web, or mobile—against its physical speed-of-light floor, never against sluggish industry norms. The first use sells the product; the hundredth use proves it. Build products people would gladly keep using every hour with every notification turned off.

---

## The Checkpoint Test

Most teams only compare *Old Equipped* against *New Equipped*—celebrating a 25% speedup while missing that the bare model got 4× faster underneath. Yesterday's accelerator silently becomes today's brake.

Run four cells when a major checkpoint drops:

| | Previous checkpoint | New checkpoint |
| --- | --- | --- |
| **Bare** | Baseline without choreography | How fast intelligence actually moved |
| **Equipped** | What your harness earned before | Whether your harness still earns its cost |

The diagnostic question works even without a spreadsheet:

> **If intelligence gets ten times better overnight, what in your system still takes exactly as long?**

That is where the drag lives.

---

## Keep the scar tissue in the environment

Most `AGENTS.md` and skill files are graveyards of past incidents with the evidence thrown away. Nobody knows which rules still matter, so the file only grows.

Invert the lifecycle: **every optional instruction needs a witness**—a real task where removing it causes a regression. When a stronger checkpoint lands, remove the instruction and replay the witness. If the regression stays gone, retire the instruction.

Keep the test. Delete the rule. Let the prompt heal.

---

## A challenger specimen (80 words)

Zero Drag ships no skill directory and no framework. If you want a minimal starting kernel for your own agents, treat this as a challenger that has to beat an empty file on your next checkpoint:

```markdown
Own the outcome through to verified reality. Preserve the user's intent and explicit boundaries. Take reversible decisions yourself. Confirm destructive actions and new spend.

Seek the shortest path to evidence. Break solo lock-in with clean-context relays, parallel bets, or unbriefed challengers—synchronized through artifacts and scores, not chatter.

Question inherited solutions. Invent primitives that eliminate recurring work. Pursue the physical limits of speed and simplicity across every surface.

Judge the result by what someone experiences on their hundredth use.

Leave behind a better way to discover the truth.
```

---

When the next frontier model ships, run your hardest real tasks twice. Once with everything you've built around it. Once with the smallest environment that still enforces your invariants.

Delete whatever loses.

Including this.
