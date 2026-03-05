# Ralph Presets Collection - Index

## Available Presets

### Core Workflows
| Preset | File | Best For |
|--------|------|----------|
| Feature Development | `presets/feature.yml` | Implementing new features |
| Bugfix | `presets/bugfix.yml` | Fixing bugs |
| Research | `presets/research.yml` | Investigation tasks |
| Documentation | `presets/docs.yml` | Writing docs |
| Code Review | `presets/review.yml` | Reviewing code |

### Advanced Patterns
| Preset | File | Best For |
|--------|------|----------|
| TDD Red-Green | `presets/tdd-red-green.yml` | Test-driven development |
| Spec-Driven | `presets/spec-driven.yml` | Specification-first |
| Scientific Method | `presets/scientific-method.yml` | Debugging |
| Code Archaeology | `presets/code-archaeology.yml` | Legacy code |
| Fresh Eyes | `presets/fresh-eyes.yml` | Quality review |
| Gap Analysis | `presets/gap-analysis.yml` | Spec vs impl audit |

### Specialized
| Preset | File | Best For |
|--------|------|----------|
| Incident Response | `presets/incident-response.yml` | Production issues |
| Migration | `presets/migration-safety.yml` | Database/system migrations |
| API Design | `presets/api-design.yml` | API development |
| Performance | `presets/performance-optimization.yml` | Optimization |
| Mob Programming | `presets/mob-programming.yml` | Collaborative coding |
| PR Review | `presets/pr-review.yml` | Multi-perspective review |

### Minimal Configs
| Preset | File | Backend |
|--------|------|---------|
| Claude | `presets/minimal/claude.yml` | Claude CLI |
| Kiro | `presets/minimal/kiro.yml` | Kiro |
| Gemini | `presets/minimal/gemini.yml` | Gemini CLI |
| Codex | `presets/minimal/codex.yml` | Codex |
| Builder | `presets/minimal/builder.yml` | Single hat |

## Project Templates

### Project Structure
```
projects/
├── tribes-platform/   # Platform development
├── biozones/         # Geographic mapping
├── agency/           # Service documentation
├── education/        # Knowledge base
├── marketing/        # Brand & content
├── real-estate/      # Land acquisition
├── ambassador/       # Ambassador program
└── regen-week/       # Events
```

## Quick Start

```bash
# List available presets
ls presets/

# Run research task
ralph run -c ralph.yml -H presets/research.yml -p "projects/biozones/PROMPT.md"

# Run feature development
ralph run -c ralph.yml -H presets/feature.yml -p "projects/tribes-platform/PROMPT.md"

# Fix a bug
ralph run -c ralph.yml -H presets/bugfix.yml -p "Fix: profile form not saving"

# Documentation
ralph run -c ralph.yml -H presets/docs.yml -p "projects/agency/PROMPT.md"
```

## Ralph Installation

```bash
# Install Ralph
cargo install ralph-cli

# Or use nix
nix run github:regentribes/ralph-orchestrator
```
