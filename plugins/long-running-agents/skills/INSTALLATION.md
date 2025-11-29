# Installation Guide

## Prerequisites

- Claude Code CLI installed
- Git available in your environment
- Python 3.8+ (for utility scripts)

## Installation Steps

### 1. Extract the Package

```bash
unzip long-running-agent-harness.zip
cd long-running-harness
```

### 2. Install the Skill

Copy the skill to your Claude Code skills directory:

```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Copy the skill
cp -r skills/long-running-agent-harness ~/.claude/skills/
```

### 3. Install Commands (Optional but Recommended)

Copy the slash commands to your Claude Code commands directory:

```bash
# Create commands directory if it doesn't exist  
mkdir -p ~/.claude/commands

# Copy commands
cp commands/*.md ~/.claude/commands/
```

### 4. Verify Installation

```bash
# Check skill is in place
ls ~/.claude/skills/long-running-agent-harness/SKILL.md

# Check commands are in place
ls ~/.claude/commands/
```

## Usage

### Start a New Project

```
/init-project <your project description>
```

Or manually trigger by asking Claude to:
> Initialize a long-running agent harness project for [your project description]

### Continue Work

```
/continue-work
```

Or ask Claude to:
> Continue work on this project using the long-running agent harness methodology

### Check Status

```
/check-status
```

Or ask Claude to:
> Show the current status of this long-running agent project

## Directory Structure After Installation

```
~/.claude/
├── skills/
│   └── long-running-agent-harness/
│       ├── SKILL.md
│       ├── references/
│       │   ├── initializer-agent.md
│       │   └── coding-agent.md
│       ├── templates/
│       │   ├── feature_list.json
│       │   ├── claude-progress.txt
│       │   └── init.sh
│       └── scripts/
│           ├── validate_features.py
│           ├── update_feature.py
│           └── show_status.py
└── commands/
    ├── init-project.md
    ├── continue-work.md
    └── check-status.md
```

## Verification Test

Create a test project:

```
/init-project Create a simple hello world web server
```

You should see:
1. `feature_list.json` created with features
2. `init.sh` created
3. `claude-progress.txt` created
4. Git repository initialized

## Troubleshooting

### Skill Not Found

If Claude doesn't recognize the skill:
1. Verify the path: `~/.claude/skills/long-running-agent-harness/SKILL.md`
2. Check SKILL.md has valid YAML frontmatter
3. Restart Claude Code

### Commands Not Working

If slash commands aren't recognized:
1. Verify files are in `~/.claude/commands/`
2. Ensure files have `.md` extension
3. Check file permissions are readable

### Scripts Not Executing

If Python scripts fail:
```bash
# Make scripts executable
chmod +x ~/.claude/skills/long-running-agent-harness/scripts/*.py

# Test manually
python ~/.claude/skills/long-running-agent-harness/scripts/show_status.py
```
