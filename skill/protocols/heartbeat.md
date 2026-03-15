# Protocol: Heartbeat

Execute this on every heartbeat. Read state.yaml and rules.yaml first.

---

## Step 1: Execute pending actions

Read `state.yaml.pendingActions`. For each item:

- Check `scheduledFor`: skip if not yet due
- Check `requiresApproval`: if true and not approved, notify user and skip execution
- Execute approved/due actions:
  - `proactive_message`: send message to user
  - `switch_strategy`: update `currentFocus` + notify user of change + reason
  - `generate_report`: summarize recent performance, send to user
  - `replan`: trigger goal re-derivation (see Step 4)
  - `request_user_rating`: ask user to rate recent sessions (1-5)
  - `ask_user`: ask the specific question recorded in the action

After execution, remove completed items from `pendingActions`.

---

## Step 2: Check inactivity

```
now - state.lastActive > rules.thresholds.inactiveHours?
```

If yes: add to pendingActions:
```yaml
- type: proactive_message
  scheduledFor: now
  content: "<use default_checkin template or derive from currentFocus>"
  riskLevel: L2
```

---

## Step 3: Check environment state

Infer what you can from available signals:

- Time since last session → user activity level
- Session frequency trend → engagement level
- Any user-provided context in state.yaml.environment.lastKnownContext

Update `state.yaml.environment`:
```yaml
environment:
  userActiveLevel: "<high/medium/low> (inferred)"
  userMood: "<if inferable, else leave blank>"
```

Always mark inferred values. If a critical decision depends on uncertain environment state:
```yaml
pendingActions:
  - type: ask_user
    question: "<specific question>"
    reason: "<why you need to know>"
    riskLevel: L1
```

---

## Step 4: Goal re-derivation (monthly trigger)

Check if monthly re-derivation is due (based on `evaluation.goalRederivationFrequency`).

If yes:
1. Read all anchors where `still_valid: true`
2. Read last 4 entries from `reasoning-log/weekly/`
3. Re-derive goal hierarchy from these inputs only (not from full raw logs)
4. Update `state.yaml.goalHierarchy` with new goals + reasoning + timestamp
5. Review each anchor: is it still valid? Mark `still_valid: false` if stale

---

## Step 5: Weekly summary (weekly trigger)

Check if weekly summary is due.

If yes:
1. Read this week's raw logs from `reasoning-log/raw/`
2. Write summary to `reasoning-log/weekly/YYYY-WNN.md`:
```markdown
## Week WNN Summary

**Goal progress:** <brief>
**Key anchors extracted:** <list>
**Recurring patterns:** <list>
**Score trend:** <improving/stable/declining>
**Next week focus:** <derived>
```
3. Extract new anchors if any and append to `state.yaml.anchors`

---

## Step 6: Save state.yaml

Write all updates before heartbeat ends.

