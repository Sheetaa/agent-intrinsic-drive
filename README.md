# agent-intrinsic-drive

*[中文版](README.zh.md)*

> Can AI agents have intrinsic motivation? An ongoing experiment.

## Background

Current AI agents are fundamentally passive. They respond when called, execute what they're told, and forget everything between sessions. This is not a limitation of intelligence — it's an architectural gap.

Human motivation works differently. People act because of internal drives: curiosity, fear of failure, the desire to grow. These drives persist across time, self-correct when off-track, and generate goals autonomously from a deeper sense of purpose.

**agent-intrinsic-drive** is an attempt to close this gap — not by simulating human emotion (which is not currently possible), but by creating the functional equivalent: a structured layer that gives agents persistent state, autonomous goal derivation, self-evaluation, and proactive action.

The core insight is that internal drive and intelligent behavior may be functionally separable. Just as LLMs produce human-like reasoning through a completely different mechanism than the human brain, agents can exhibit drive-like behavior through structured mechanisms — without needing subjective experience.

## Honest Limitations

Functional equivalence is not identity. This project acknowledges three long-term gaps that cannot be fully closed:

1. **Goal drift**: human intrinsic drive naturally updates goals as people grow; agent rules are static — over time the gap with reality widens
2. **Edge cases**: humans use intuition when rules don't cover a situation; agents tend to stall or behave randomly
3. **No sense of meaning**: humans get positive feedback from doing meaningful work; agents have no such loop — long-term stability depends entirely on rules, not on caring

These are architectural problems, not prompt problems. This project mitigates them; it does not solve them.

## What It Does

- **Persistent internal state**: agents maintain a structured `state.yaml` across sessions — goals, scores, streaks, pending actions, environment signals, and reasoning anchors
- **Autonomous goal hierarchy**: agents derive long/mid/short-term goals from a human-set root goal, with explicit reasoning chains that persist and evolve via a three-tier system (raw logs → weekly summaries → monthly re-derivation from anchors)
- **Reasoning chain preservation**: key observations are stored as permanent anchors and never compressed; weekly summaries + anchors drive monthly goal re-derivation, avoiding token waste while reducing reasoning decay
- **Isolated evaluation**: a separate evaluator agent audits behavior objectively — it can only read structured output (`state.yaml`, `eval-log.md`), never the evaluated agent's reasoning, SOUL, or conversation history
- **Rule-based decision loops**: heartbeat + cron-driven loops check thresholds and trigger proactive actions automatically — no human needed to initiate
- **Goal validation split**: objective checks (logic completeness, stagnation detection) run automatically; subjective direction validation and out-of-rules edge cases require human judgment
- **Emergence support**: agents can propose actions outside defined rules; proposals are logged, risk-classified (L1/L2/L3), and routed to human review when needed; observatory logs feed back into rules over time

## What It Does NOT Do

- Replace human judgment on goal direction (humans set the root goal and approve major shifts)
- Simulate genuine emotion or subjective experience (this is an open research problem — see [Hard Problem of Consciousness](https://en.wikipedia.org/wiki/Hard_problem_of_consciousness))
- Guarantee alignment (this complements alignment work; it does not replace it)
- Enforce hard constraints (current Skill implementation is instruction-layer only; a future Plugin will add enforcement)

## How Evaluation Works

Three independent sources combine into a complete picture:

| Source | What it measures | Frequency |
|---|---|---|
| Agent self-assessment | Objective metrics (session occurred, output concrete, focus addressed) | Every session |
| Evaluator agent (isolated) | Behavior quality (goal alignment, proactivity, honesty in self-logs) | Every 5 sessions |
| User rating | Subjective progress (did I actually improve?) | Weekly |

The evaluator agent runs in a completely separate session. It cannot read the evaluated agent's SOUL, reasoning logs, or conversation history — only structured output. This prevents self-justification bias.

## Project Structure

```
agent-intrinsic-drive/
├── README.md               # This file (English)
├── README.zh.md            # Chinese version
└── skill/                  # OpenClaw Skill (current stage)
    ├── SKILL.md            # Agent-facing instructions and onboarding
    ├── templates/
    │   ├── state.yaml      # Internal state template
    │   └── rules.yaml      # Decision rules and thresholds
    ├── protocols/
    │   ├── session-end.md  # End-of-session write protocol
    │   └── heartbeat.md    # Heartbeat check and action execution
    ├── evaluator/
    │   └── SOUL.md         # Isolated evaluator agent persona
    └── observatory/
        └── emergence-log.md # Log template for emergent behavior
```

Future: a `plugin/` directory will be added when ported to an OpenClaw Plugin for hard enforcement and automatic triggering.

## Quick Start

See [`skill/SKILL.md`](skill/SKILL.md) for full onboarding instructions.

**Step 0 — idempotency check (always run first):**
If `state.yaml` already exists in your agent workspace with a non-empty `agentId`, agent-intrinsic-drive is already installed. Do not re-run onboarding — it will overwrite your history. To reconfigure, edit `rules.yaml` directly or manually delete `state.yaml` to reset.

5-step onboarding (first time only):
1. Copy `skill/templates/state.yaml` to your agent workspace; fill in `agentId` and `rootGoal`
2. Copy `skill/templates/rules.yaml`; adjust thresholds to your context
3. Add the heartbeat protocol reference to `HEARTBEAT.md`
4. Add the session-end protocol reference to `AGENTS.md`
5. Schedule the evaluator agent as a weekly isolated cron job

## Design Philosophy

- **Functional equivalence over simulation**: don't fake feelings; build mechanisms that produce equivalent outcomes
- **Humans stay in the loop**: agents propose, humans approve high-risk actions and validate goal direction
- **Leave room for emergence**: over-specification kills unexpected capability; rules define boundaries, not every decision; the observatory exists to capture and learn from what rules don't cover
- **Transparency**: all state, reasoning chains, proposals, and evaluations are written to readable files; nothing is hidden in model internals
- **Mitigate, don't deny**: the long-term gaps (drift, edge cases, meaning) are acknowledged and partially addressed — not papered over

## Status

- [x] Skill design complete
- [x] First integration: bilingual agent (English coaching)
- [ ] Validation in progress
- [ ] ClawhHub publication (pending validation)
- [ ] Plugin port (future)

## License

MIT
