# /coordinate

Run continuous coding sessions, automatically progressing through features until complete or blocked.

## Usage

```
/coordinate [options]
```

Options:
- `--max N` - Maximum features to complete (default: unlimited)
- `--until F00X` - Stop after completing specific feature
- `--skip-sanity` - Skip sanity tests between features (faster but riskier)

## What This Command Does

Unlike `/continue-work` which handles a single feature, `/coordinate` runs a continuous loop:

```
WHILE features remain incomplete:
    1. Execute coding agent workflow for one feature
    2. Verify feature completed successfully
    3. Check for blockers
    4. Immediately continue to next feature
```

## Example

```
/coordinate
```

This will:
1. Check current progress
2. Implement features one by one
3. Continue until all pass or a blocker is hit

## Instructions for Claude

When this command is invoked, you are acting as the **Coordinator Agent**:

1. Read the coordinator agent instructions:
   ```
   /mnt/skills/long-running-agent-harness/agents/coordinator-agent.md
   ```

2. Begin the coordination loop:

   ```
   🔄 STARTING COORDINATION SESSION
   
   Progress: X/Y features (Z%)
   
   Beginning continuous feature implementation...
   ```

3. For each feature:
   - Execute the COMPLETE coding agent workflow
   - Do NOT wait for user input between features
   - Only pause on genuine blockers

4. Track progress:
   - Count sessions completed
   - Note features finished
   - Log any blockers encountered

5. End conditions:
   - ✅ All features pass → Celebrate and summarize
   - 🛑 Blocker → Document and explain what's needed
   - 🛑 User interrupt → Save state and summarize progress

## Self-Continuation Protocol

After completing each feature, immediately say:

```
✅ Feature F00X complete. Progress: A/B features (C%).

Continuing to F00Y: [description]...

[Begin coding agent workflow]
```

Do NOT:
- Ask "Should I continue?"
- Wait for user confirmation
- Stop after one feature
- Implement the feature yourself

DO:
- Keep working until done or blocked
- Maintain momentum
- Handle failures gracefully
- use the /continue-work command to call the @agent-coding-agent

## Example Session Output

```
🔄 COORDINATION SESSION
   Starting progress: 5/20 features (25%)

📋 Feature F006: User can edit profile
   → Implementing... ✓
   → Testing... ✓
   → Committing... ✓
   ✅ Complete

📋 Feature F007: User can upload avatar
   → Implementing... ✓
   → Testing... ✓
   → Committing... ✓
   ✅ Complete

📋 Feature F008: Email verification
   → Implementing... ⚠️ needs SMTP config
   → Documenting blocker...
   🛑 Blocked - requires SMTP credentials

📊 SESSION SUMMARY
   Features completed: 2
   Current progress: 7/20 (35%)
   Blocker: F008 needs SMTP configuration
   
   To continue after providing SMTP config:
   /coordinate
```

## Integration with External Orchestrator

For truly autonomous operation across context windows, use the Python orchestrator:

```bash
python scripts/orchestrator.py --until-complete
```

This runs outside Claude and handles session restarts automatically.
