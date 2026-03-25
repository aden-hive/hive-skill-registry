# Contributing to the Hive Skill Registry

Thank you for your interest in contributing! The Hive Skill Registry is a curated community index of Agent Skills for the [Hive framework](https://github.com/aden-hive/hive). Each skill is a directory with a `SKILL.md` file that gives an AI assistant instructions for a specific capability.

## Issue Assignment Policy

To prevent duplicate work:

1. **Find an issue** — browse existing issues or create a new one
2. **Claim it** — leave a comment (e.g., *"I'd like to work on this!"*)
3. **Wait for assignment** — a maintainer will assign you within 24 hours
4. **Submit your PR** — once assigned, you're ready to contribute

> **Note:** PRs for unassigned issues may be delayed or closed if someone else was already assigned.

### Exceptions (No Assignment Needed)

- **Documentation:** fixing typos or clarifying instructions
- **Micro-fixes:** under 20 lines changed, no logic changes

## Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/hive-skill-registry.git
   cd hive-skill-registry
   ```
3. Copy the template:
   ```bash
   cp -r registry/_template registry/skills/your-skill-name
   ```
4. Edit `registry/skills/your-skill-name/SKILL.md` (see format below)
5. Create a feature branch and submit a PR:
   ```bash
   git checkout -b feat/add-your-skill-name
   git add registry/skills/your-skill-name
   git commit -m "feat(skill): add your-skill-name"
   git push -u origin feat/add-your-skill-name
   ```

## Skill Format

Every skill lives in its own directory under `registry/skills/` and must contain a `SKILL.md` file.

### Directory Structure

```
your-skill-name/
├── SKILL.md          # Required — metadata + instructions
├── scripts/          # Optional — executable helpers
├── references/       # Optional — detailed docs loaded on demand
├── assets/           # Optional — templates, config files
└── evals/            # Optional — evaluation tests
```

### SKILL.md Structure

A `SKILL.md` has two parts: YAML frontmatter at the top, then markdown instructions.

**Frontmatter fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Kebab-case identifier. Must match the directory name. |
| `description` | Yes | What the skill does and when to use it. |
| `license` | No | License type (e.g., `Apache-2.0`). |
| `type` | No | Skill category: `utility`, `foundational`, `procedural`, `workflow-orchestrator`. |
| `metadata` | No | Object with `author`, `version`, `type`, or other key-value pairs. |
| `requires` | No | List of dependency skill names. |
| `tags` | No | List of tags for discovery. |

**Example** (from the hive repo):

```yaml
---
name: hive-credentials
description: Set up and install credentials for an agent. Detects missing credentials from agent config, collects them from the user, and stores them securely.
license: Apache-2.0
metadata:
  author: hive
  version: "2.3"
  type: utility
---

# Setup Credentials

Interactive credential setup for agents with multiple authentication options.

## When to Use

- Before running or testing an agent for the first time
- When `AgentRunner.run()` fails with "missing required credentials"
- When a user asks to configure credentials for an agent

## Workflow

### Step 1: Identify the Agent
Determine which agent needs credentials...

### Step 2: Detect Missing Credentials
Use the `check_missing_credentials` MCP tool...
```

**Markdown body guidelines:**
- Start with a `#` title and a one-line summary
- Include a `## When to Use` section with bullet points — this is how agents decide to activate the skill
- Include a `## Workflow` section with numbered steps
- Add `## Prerequisites` if the skill depends on specific tools or setup
- Keep it under 500 lines — put detailed docs in `references/`

## Naming Conventions

- **Kebab-case only:** `deep-research`, not `Deep_Research`
- **Letters, numbers, hyphens:** no underscores, spaces, or special characters
- **No leading/trailing hyphens:** `research`, not `-research-`
- **No consecutive hyphens:** `deep-research`, not `deep--research`
- **Directory name must match the `name` field** in your SKILL.md frontmatter

## Trust Tiers

Every skill in the registry has a trust tier:

| Tier | Description |
|------|-------------|
| `official` | Maintained by the Hive core team. |
| `verified` | Community-contributed, reviewed and approved by maintainers. |
| `community` | Submitted by contributors, passes basic CI validation. |

New submissions start as **community**. To request **verified** status, your skill must have been merged for at least 2 weeks with no open issues, and ideally include evaluation tests in `evals/`.

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): description
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Examples:**
```
feat(skill): add deep-research
fix(skill): fix broken link in email-triage references
docs: update CONTRIBUTING with eval guidelines
```

## Bounty Points

| Contribution | Points |
|-------------|--------|
| New skill | 75 |
| Skill improvement PR | 30 |
| Skill tests/evals | 20 |
| Skill documentation | 20 |

## CI Checks

Every pull request that touches `registry/skills/` is automatically validated:

- `SKILL.md` exists and has valid YAML frontmatter
- Required fields (`name`, `description`) are present
- `name` matches the directory name and follows naming conventions
- Only allowed subdirectories are present

On merge to `main`, `skill_index.json` is automatically regenerated.

## One Skill Per PR

Keep pull requests focused — submit one skill per PR to make review easier.
