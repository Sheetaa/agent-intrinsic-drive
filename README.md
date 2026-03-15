# agent-drive

> Give any AI agent a proactive drive layer — persistent state, autonomous goal hierarchy, structured evaluation, and rule-based decision loops.

## Background

Current AI agents are fundamentally passive. They respond when called, execute what they're told, and forget everything between sessions. This is not a limitation of intelligence — it's an architectural gap.

Human motivation works differently. People act because of internal drives: curiosity, fear of failure, the desire to grow. These drives persist across time, self-correct when off-track, and generate goals autonomously from a deeper sense of purpose.

**agent-drive** is an attempt to close this gap — not by simulating human emotion (which is not currently possible), but by creating the functional equivalent: a layer that gives agents persistent state, autonomous goal derivation, self-evaluation, and proactive action.

The core insight is that internal drive and intelligent behavior may be functionally separable. Just as LLMs produce human-like reasoning through a completely different mechanism than the human brain, agents can exhibit drive-like behavior through structured mechanisms — without needing subjective experience.

## What It Does

- **Persistent internal state**: agents maintain a structured `state.yaml` across sessions, tracking goals, scores, streaks, pending actions, and environment signals
- **Autonomous goal hierarchy**: agents derive long/mid/short-term goals from a human-set root goal, with explicit reasoning chains that persist and evolve
- **Isolated evaluation**: a separate evaluator agent audits behavior objectively, without access to the evaluated agent's perspective
- **Rule-based decision loops**: heartbeat + cron-driven loops check thresholds and trigger proactive actions automatically
- **Emergence support**: agents can propose actions outside defined rules; these are logged, risk-classified, and reviewed by humans

## What It Does NOT Do

- Replace human judgment on goal direction (humans set the root goal and validate major shifts)
- Simulate genuine emotion or subjective experience (this is an open research problem)
- Guarantee alignment (this is a complement to, not a substitute for, alignment work)

## Project Structure

```
agent-drive/
├── README.md               # This file (English)
├── README.zh.md            # Chinese version
└── skill/                  # OpenClaw Skill (current stage)
    ├── SKILL.md            # Agent-facing instructions and onboarding
    ├── templates/
    │   ├── state.yaml      # Internal state template
    │   └── rules.yaml      # Decision rules template
    ├── protocols/
    │   ├── session-end.md  # End-of-session protocol
    │   └── heartbeat.md    # Heartbeat check protocol
    ├── evaluator/
    │   └── SOUL.md         # Isolated evaluator agent persona
    └── observatory/
        └── emergence-log.md # Template for logging emergent behavior
```

Future: a `plugin/` directory will be added when this is ported to an OpenClaw Plugin for harder enforcement and automatic triggering.

## Quick Start

See [`skill/SKILL.md`](skill/SKILL.md) for full onboarding instructions.

5-step summary:
1. Copy `skill/templates/state.yaml` to your agent workspace, fill in `agentId` and `rootGoal`
2. Copy `skill/templates/rules.yaml`, adjust thresholds
3. Add agent-drive heartbeat protocol to `HEARTBEAT.md`
4. Add session-end protocol to `AGENTS.md`
5. Schedule the evaluator agent as a weekly cron job

## Design Philosophy

- **Functional equivalence over simulation**: don't try to fake feelings; build mechanisms that produce equivalent behavior
- **Humans stay in the loop**: agents propose, humans approve high-risk actions and validate goal direction
- **Leave room for emergence**: over-specification kills unexpected capability; rules define boundaries, not every decision
- **Transparency**: all state, reasoning, and proposals are written to readable files; nothing is hidden

## Status

- [x] Skill design complete
- [x] First integration: bilingual agent (English coaching)
- [ ] Validation in progress
- [ ] ClawhHub publication (pending validation)
- [ ] Plugin port (future)

## License

MIT
