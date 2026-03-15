---
name: agent-intrinsic-drive
description: >
  Give any agent a proactive drive layer: persistent internal state,
  autonomous goal hierarchy, structured evaluation, and rule-based
  decision loops. Agents stop being passive responders and start acting
  like goal-oriented entities with their own decision chains.
---

# agent-intrinsic-drive

## What This Skill Does

Adds a **proactive drive layer** to any OpenClaw agent:

- Maintains persistent internal state across sessions
- Lets the agent autonomously derive mid/long/short-term goals from a human-set root goal
- Evaluates its own performance via a separate isolated evaluator agent
- Runs decision rules automatically via heartbeat + cron
- Logs emergent (out-of-rules) behavior for human review

The agent does not wait to be asked. It tracks, evaluates, and acts.

---

## Onboarding (5 Steps)

### Step 0: Check if already initialized

Before doing anything, check if agent-intrinsic-drive is already installed:

```
IF state.yaml exists in this workspace AND agentId is not empty:
  → STOP. agent-intrinsic-drive is already installed.
  → To update thresholds: edit rules.yaml directly.
  → To reconfigure from scratch: manually delete state.yaml, then re-run onboarding.
  → Do NOT re-run Steps 1-5. It will overwrite your state and history.
ELSE:
  → Proceed with Steps 1-5 below.
```

### 1. Copy state template
```bash
cp agent-drive/templates/state.yaml ~/claw-<agent>/state.yaml
```
Fill in `agentId` and `rootGoal`.

### 2. Copy rules template
```bash
cp agent-drive/templates/rules.yaml ~/claw-<agent>/rules.yaml
```
Adjust thresholds to fit your agent's context.

### 3. Add to HEARTBEAT.md
```markdown
## agent-intrinsic-drive checks
Follow protocols/heartbeat.md
```

### 4. Add to AGENTS.md
```markdown
## End of every session
Follow protocols/session-end.md
```

### 5. Add evaluator cron job
Schedule `evaluator/SOUL.md` as an isolated agent job.
Frequency: every 5 sessions or weekly (configure in `rules.yaml`).

---

## File Reference

| File | Purpose | Read/Write | Frequency |
|---|---|---|---|
| `state.yaml` | Internal state + goal hierarchy | R+W | Every session |
| `rules.yaml` | Decision rules + thresholds | R only | Config time |
| `reasoning-log/raw/` | Raw session reasoning | Append | Every session |
| `reasoning-log/weekly/` | Weekly summaries + anchors | R+W | Weekly |
| `evaluator/SOUL.md` | Isolated evaluator agent | — | Every 5 sessions |
| `observatory/emergence-log.md` | Out-of-rules proposals + observations | Append | As needed |

---

## Decision Loop (How It Works)

```
heartbeat fires
  → read state.yaml + rules.yaml
  → execute pendingActions (due items)
  → check all thresholds
      inactiveHours exceeded?     → proactive_message
      lowScore streak hit?        → switch_strategy + notify
      userRating fail streak?     → generate_report + notify
      goalStagnation exceeded?    → replan + notify
  → check environment state
      infer what can be inferred
      mark inferred values as "inferred: true"
      if confidence low on critical decision → add to pendingActions: ask_user
  → write updated state.yaml

cron fires (weekly)
  → run evaluator agent (isolated session)
  → evaluator reads state.yaml + eval-log only
  → evaluator writes behaviorRating back to state.yaml

cron fires (monthly)
  → re-derive goal hierarchy
  → input: anchors + last 4 weekly summaries
  → output: updated goalHierarchy in state.yaml
  → review anchors: mark stale ones still_valid: false
```

---

## Agent Autonomy Rules

Agents can propose actions outside the rules. All proposals:
1. Written to `observatory/emergence-log.md` with reasoning
2. Classified by risk level (agent self-labels, evaluator audits)

**Risk levels:**

| Level | Condition | Handling |
|---|---|---|
| L1 Low | Internal only + fully reversible | Execute immediately, log reason |
| L2 Medium | Affects user experience OR partially reversible | Notify user before executing, user can block |
| L3 High | Affects external systems OR irreversible | Require explicit human approval |

---

## Evaluator Agent Isolation Rules

The evaluator MUST:
- Run in a completely separate session (isolated cron job)
- Only read: `state.yaml`, `eval-log.md`
- Never read: full conversation history, agent's SOUL.md, raw reasoning logs
- Use evaluation criteria defined in its own SOUL.md only (not inherited from evaluated agent)
- Get the root goal only from `state.yaml.rootGoal` (human-written, not agent-derived)

---

## What the Agent Must NOT Do

- Modify `rules.yaml` autonomously
- Read the evaluator's SOUL.md or session
- Override L2/L3 risk actions without human confirmation
- Skip writing to `state.yaml` after a session
- Compress anchors (they are permanent until marked stale by monthly re-derivation)

