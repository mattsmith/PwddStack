# PwddStack

A curated collection of Claude Code skills for solo developers and small teams. Cherry-picked methodologies from the best open-source skill ecosystems, adapted for standalone use.

## Skills

### PwddStack Originals (`skills/pwddstack/`)

Five skills extracted and adapted from [gstack](https://github.com/garrytan/gstack), stripped of external dependencies for standalone use:

| Skill | Command | What it does |
|-------|---------|-------------|
| **CSO** | `/cso` | 13-phase security audit: secrets archaeology, supply chain, OWASP Top 10, STRIDE threat modeling, LLM/AI security |
| **QA** | `/qa` | Browser-based QA testing with atomic fix loop, health scoring, and regression test generation |
| **Ship** | `/ship` | Automated shipping pipeline: tests, coverage audit, specialist reviews, version bump, changelog, PR creation |
| **Office Hours** | `/office-hours` | Product diagnostic (YC-style forcing questions) or design partner brainstorming. Design doc output only. |
| **Investigate** | `/investigate` | Systematic debugging with root cause iron law, scope-locked editing, and 3-strike escalation |

### Superpowers (`skills/superpowers/`)

The full [superpowers](https://github.com/anthropics/claude-code-plugins) skill suite (v5.0.7) by Jesse Vincent:

| Skill | What it does |
|-------|-------------|
| **brainstorming** | Structured creative exploration before implementation |
| **dispatching-parallel-agents** | Coordinate independent parallel subagent work |
| **executing-plans** | Execute implementation plans with review checkpoints |
| **finishing-a-development-branch** | Guide branch completion: merge, PR, or cleanup |
| **receiving-code-review** | Handle code review feedback with technical rigor |
| **requesting-code-review** | Verify work meets requirements before merging |
| **subagent-driven-development** | Execute plans with independent subagent tasks |
| **systematic-debugging** | Structured debugging before proposing fixes |
| **test-driven-development** | TDD workflow: failing test first, then implementation |
| **using-git-worktrees** | Isolated git worktrees for feature work |
| **using-superpowers** | Skill discovery and routing |
| **verification-before-completion** | Evidence-based verification before claiming done |
| **writing-plans** | Design implementation plans before coding |
| **writing-skills** | Create and test new skills |

## Installation

Copy to your Claude Code skills directory:

```bash
# Clone
git clone https://github.com/mattsmith/PwddStack.git

# Install PwddStack skills
cp -r PwddStack/skills/pwddstack ~/.claude/skills/

# Install superpowers (if not already installed via plugins)
cp -r PwddStack/skills/superpowers ~/.claude/skills/
```

Or cherry-pick individual skills:

```bash
# Just the security audit
mkdir -p ~/.claude/skills/pwddstack
cp PwddStack/skills/pwddstack/cso.md ~/.claude/skills/pwddstack/
```

## Credits & Inspiration

- **[gstack](https://github.com/garrytan/gstack)** by [Garry Tan](https://github.com/garrytan) — The PwddStack skills (CSO, QA, Ship, Office Hours, Investigate) are adapted from gstack's methodology. Garry's work building a full "software factory" from Claude Code skills was the direct inspiration for this collection. gstack is MIT licensed.

- **[superpowers](https://github.com/anthropics/claude-code-plugins)** by [Jesse Vincent](https://github.com/obra) — The superpowers skill suite is included under its MIT license (see `LICENSE-superpowers`). These provide the foundational development workflow: TDD, planning, debugging, code review, and verification.

## License

PwddStack original skills: MIT License

Superpowers skills: MIT License (Jesse Vincent) — see `LICENSE-superpowers`

The gstack-derived skills are original adaptations inspired by gstack's methodology (MIT licensed by Garry Tan).
