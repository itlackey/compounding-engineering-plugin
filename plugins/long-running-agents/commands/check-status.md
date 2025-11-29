# /check-status

Display current project status including feature progress, recent activity, and next steps.

## Usage

```
/check-status [--verbose]
```

## What This Command Shows

1. **Feature Progress** - Visual progress bar and counts
2. **Next Features** - Highest priority failing features to work on
3. **Recent Git History** - Last 5-10 commits
4. **Last Session Summary** - What was done in the previous session
5. **Category Breakdown** - Progress by feature category (with --verbose)

## Example Output

```
============================================================
 Long-Running Agent Harness - Project Status
============================================================

📊 Feature Progress
   Project: Todo Application
   [████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 45/150 (30.0%)
   ✅ Passing: 45
   ❌ Failing: 105

📋 Next Features to Implement:
   1. 🟠 [F046] User can filter tasks by category
   2. 🟠 [F047] User can sort tasks by due date
   3. 🟡 [F048] Dashboard shows completion statistics
   4. 🟡 [F049] User receives notification for due tasks
   5. 🟢 [F050] User can export tasks to CSV

📜 Recent Git History:
   a1b2c3d feat(tasks): implement task editing
   e4f5g6h feat(auth): add password reset flow
   i7j8k9l fix(ui): correct date picker timezone

📝 Last Session Summary:
   Session 12 - Task Editing
   Date: 2025-01-15 14:30
   Feature Worked On: F045 - User can edit existing tasks
```

## Instructions for Claude

When this command is invoked:

1. Run the status script if available:
   ```bash
   python /mnt/skills/long-running-agent-harness/scripts/show_status.py
   ```

2. Or manually gather information:
   ```bash
   cat feature_list.json | python -c "import json,sys; d=json.load(sys.stdin); print(f'Passing: {sum(1 for f in d[\"features\"] if f.get(\"passes\"))}/{len(d[\"features\"])}')"
   git log --oneline -5
   tail -50 claude-progress.txt
   ```

3. Present the information in a clear, readable format

4. Highlight the recommended next feature to work on

## Use Cases

- **Starting a session** - Quick orientation on project state
- **After a break** - Catch up on what was done
- **Progress tracking** - See completion percentage
- **Planning** - Identify next priorities
