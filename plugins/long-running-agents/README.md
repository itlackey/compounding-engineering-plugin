# Long-Running Agent Harness for Claude Code

A complete implementation of Anthropic's methodology for enabling AI agents to make consistent progress on software projects across multiple context windows.

## Overview

This package implements the two-agent architecture described in [Anthropic's engineering article](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents):

1. **Initializer Agent** - Sets up the project scaffold on first run
2. **Coding Agent** - Makes incremental progress in subsequent sessions

The core insight is that each new Claude session starts with no memory of previous sessions. This harness provides the artifacts and workflows needed to bridge that gap.

## Quick Start

### Installation

1. Copy the `skills/long-running-agent-harness/` directory to your Claude Code skills folder:
   ```
   ~/.claude/skills/long-running-agent-harness/
   ```

2. Copy command files to your Claude Code commands folder:
   ```
   ~/.claude/commands/
   ```

3. (Optional) Copy agent prompts for reference:
   ```
   ~/.claude/agents/
   ```

### Starting a New Project

```
/init-project Build a task management app with user authentication, 
task CRUD operations, categories, due dates, and a dashboard
```

This triggers the Initializer Agent workflow.

### Continuing Work

```
/continue-work
```

This triggers the Coding Agent workflow to implement the next feature.

### Checking Status

```
/check-status
```

View current progress and recommended next steps.

### Continuous Operation

For automatic progression through multiple features:

```
/coordinate
```

For fully autonomous multi-session operation:

```bash
python scripts/orchestrator.py --until-complete
```

## Package Contents

```
long-running-harness/
├── skills/
│   └── long-running-agent-harness/
│       ├── SKILL.md                    # Main skill definition
│       ├── references/
│       │   ├── initializer-agent.md    # Detailed initializer instructions
│       │   ├── coding-agent.md         # Detailed coding instructions
│       │   └── continuation-strategies.md  # Auto-continuation approaches
│       ├── templates/
│       │   ├── feature_list.json       # Feature tracking template
│       │   ├── claude-progress.txt     # Progress log template
│       │   ├── init.sh                 # Dev environment script template
│       │   └── CLAUDE.md               # Project config with continuation
│       ├── scripts/
│       │   ├── validate_features.py    # Validate feature_list.json
│       │   ├── update_feature.py       # Safely update feature status
│       │   ├── show_status.py          # Display project status
│       │   └── orchestrator.py         # External multi-session orchestrator
│       └── hooks/
│           ├── pre-session-hook.sh     # Pre-session validation
│           └── post-session-hook.sh    # Post-session continuation
├── commands/
│   ├── init-project.md                 # /init-project command
│   ├── continue-work.md                # /continue-work command
│   ├── check-status.md                 # /check-status command
│   └── coordinate.md                   # /coordinate command (continuous)
├── agents/
│   ├── initializer-agent.md            # Initializer agent prompt
│   ├── coding-agent.md                 # Coding agent prompt
│   └── coordinator-agent.md            # Coordinator agent prompt
└── docs/
    ├── README.md                       # This file
    └── INSTALLATION.md                 # Installation instructions
```

## How It Works

### The Problem

When Claude works on complex projects, two failure modes occur:

1. **One-shotting** - Trying to do too much at once, leaving incomplete code
2. **Premature completion** - Declaring victory before the project is actually done

### The Solution

#### Structured Artifacts

Three files bridge the gap between sessions:

| File | Purpose |
|------|---------|
| `feature_list.json` | Comprehensive feature tracking with pass/fail status |
| `claude-progress.txt` | Session-by-session progress log |
| `init.sh` | Development environment startup script |

#### Two-Agent Architecture

**Initializer Agent (First Session)**
- Analyzes requirements
- Creates comprehensive feature list (50-200+ features)
- Sets up development environment
- Makes initial git commit

**Coding Agent (All Subsequent Sessions)**
1. Orients by reading progress files and git log
2. Starts development environment
3. Runs sanity test on basic functionality
4. Selects ONE failing feature
5. Implements the feature
6. Tests end-to-end
7. Updates feature status (only after verification)
8. Commits with descriptive message
9. Updates progress log

### Key Design Decisions

1. **JSON for features** - Claude is less likely to inappropriately modify JSON than Markdown

2. **One feature at a time** - Prevents trying to do too much and leaving incomplete work

3. **End-to-end testing required** - Features aren't marked as passing until properly verified

4. **Progress file + Git** - Dual system ensures context is preserved even if one fails

5. **Strong guardrails** - Explicit rules against editing feature descriptions or removing features

## Continuous Operation

The harness supports three levels of automation for working through features:

### Level 1: In-Context Continuation

Claude continues to the next feature within a single session. Enable by:
- Using the `/coordinate` command
- Adding continuation instructions to project's CLAUDE.md

### Level 2: External Orchestrator

A Python script manages multiple Claude sessions:

```bash
# Run until all features complete
python scripts/orchestrator.py --until-complete

# Run up to 20 sessions
python scripts/orchestrator.py --max-sessions 20

# Custom failure threshold
python scripts/orchestrator.py --until-complete --max-failures 5
```

### Level 3: Hooks

Shell scripts that run before/after each session:

```bash
# Install hooks
cp hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh

# Enable auto-continue
AUTO_CONTINUE=true claude ...
```

### Choosing a Strategy

| Project Size | Features | Recommended Approach |
|-------------|----------|---------------------|
| Small | <20 | `/coordinate` command |
| Medium | 20-50 | Coordinator + manual restarts |
| Large | 50+ | External orchestrator |

## Usage Guidelines

### For Project Initialization

1. Provide a clear project description
2. Let the initializer create the feature list
3. Review the generated features for completeness
4. Add any missing features manually if needed

### For Coding Sessions

1. Always start with `/continue-work` or read the coding agent instructions
2. Work on exactly ONE feature per session
3. Test thoroughly before marking complete
4. Commit early and often
5. Update progress file before ending

### For Feature Management

```bash
# Validate feature list
python scripts/validate_features.py

# Mark feature as passing (after testing!)
python scripts/update_feature.py F001 pass

# Mark feature as failing (if regression found)
python scripts/update_feature.py F001 fail

# Show project status
python scripts/show_status.py
```

## Best Practices

### DO

- Create comprehensive feature lists upfront
- Work on one feature at a time
- Test end-to-end before marking complete
- Write descriptive git commits
- Update progress file every session
- Leave the codebase in a clean state

### DON'T

- Try to implement multiple features at once
- Mark features as passing without testing
- Edit or remove feature descriptions
- Skip the orientation phase
- Leave uncommitted changes
- Forget to update progress file

## Troubleshooting

### "Feature list is getting corrupted"

Use `validate_features.py` to check for issues. Only update features using the provided scripts.

### "Progress not being tracked"

Ensure every session ends with:
1. Git commit for code changes
2. Progress file update
3. Final commit for progress file

### "Agent keeps trying to do too much"

The coding agent prompt explicitly limits work to one feature. If this persists, ensure you're using the full coding agent instructions.

### "Tests passing but feature doesn't work"

End-to-end testing (browser automation for web apps) is critical. Unit tests and curl commands are insufficient.

## Customization

### Adding Project-Specific Features

Edit `feature_list.json` to add features. Always include:
- Unique ID (e.g., F001, F002)
- Clear, testable description
- Verification steps
- Priority level
- `"passes": false` initially

### Custom init.sh

Modify the init.sh template for your stack:
- Database setup
- Environment variables
- Multiple services
- Custom test commands

### Extending the Workflow

The agents and commands can be customized for:
- Different testing frameworks
- CI/CD integration
- Team-specific conventions
- Additional artifact types

## References

- [Anthropic Engineering: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude 4 Prompting Guide: Multi-Context Window Workflows](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices#multi-context-window-workflows)
- [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)

## License

This implementation is provided for educational and practical use. The methodology is based on Anthropic's publicly shared engineering practices.
