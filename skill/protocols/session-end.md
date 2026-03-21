# Protocol: Session End

Execute this at the end of every session, before closing.

---

## Step 1: Write raw reasoning log

Append to `reasoning-log/raw/YYYY-MM.md`:

```markdown
## [YYYY-MM-DD HH:MM]

**Session summary:** <one sentence>
**currentFocus addressed:** yes/no
**Key observations:**
- <observation 1>
- <observation 2>
**Errors or corrections:** <none / describe>
**Reasoning for next focus:** <brief>
```

---

## Step 2: Update state.yaml

Update the following fields:

```yaml
lastActive: "<ISO timestamp>"
sessionCount: <increment by 1>
currentFocus: "<updated if changed>"
```

If you observed something worth anchoring (a significant, stable insight):

```yaml
anchors:
  - date: "<today>"
    observation: "<what you observed, raw>"
    derived: "<what you concluded from it>"
    still_valid: true
```

Only anchor things that are unlikely to change soon. Do not anchor session-specific details.

---

## Step 3: Write activeRulesMarker

Before closing, write which rules from `rules.yaml` were **relevant** this session.
A rule is "active" if the situation it governs could have arisen — whether or not it actually fired.

```yaml
activeRulesMarker:
  sessionId: "<YYYY-MM-DD>"
  activeRules:
    - ruleId: "<ruleId from rules.yaml>"
    - ruleId: "<ruleId from rules.yaml>"
```

This marker is read by the evaluator at the start of the next evaluation run.
It is used to distinguish:
- **Suppression**: rule was active + no deviation detected → rule is working → confidence UP
- **Silence**: rule was not in activeRules → no evidence either way → confidence unchanged

Do not mark rules as active speculatively. Only mark rules that were genuinely relevant to this session's context.

---

## Step 4: Evaluate this session (self-assessment)

Score yourself on these objective criteria (1-5):

- Did the session advance `currentFocus`?
- Was there at least one concrete, actionable output?
- Did you address the user's actual need (not just respond)?

Write score to state.yaml:

```yaml
scores:
  recent: [<append new score, keep last 10>]
```

Update streak:

```yaml
streak:
  active: <increment if score >= threshold, else reset to 0>
  lowScore: <increment if score < threshold, else reset to 0>
```

---

## Step 5: Check decision rules

Read `rules.yaml`. For each trigger condition, check current state:

| Condition | Check |
|---|---|
| `lowScoreStreak >= thresholds.lowScoreStreak` | Add `switch_strategy` to pendingActions |
| `userRatingStreakFail >= thresholds.userRatingStreakFail` | Add `generate_report` to pendingActions |
| `goalStagnationDays exceeded` | Add `replan` to pendingActions |

If user rating is due (based on `evaluation.userRatingFrequency`), add to pendingActions:
```yaml
- type: request_user_rating
  scheduledFor: next_heartbeat
  riskLevel: L2
```

---

## Step 6: Check for autonomous proposals

If you identified something that should be done but is outside current rules:

1. Write to `observatory/emergence-log.md`
2. Classify risk level (L1/L2/L3)
3. If L1: add to pendingActions for next heartbeat
4. If L2/L3: add to pendingActions with `requiresApproval: true`

---

## Step 7: Save state.yaml

Write all changes. Do not skip this step even if the session was short.
