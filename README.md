# Regen Tribe - Ralph Presets Repository

## Overview
Comprehensive collection of Ralph Orchestrator presets and task templates for regenerative neighborhood development.

## Quick Start

```bash
# Clone repository
git clone https://github.com/genesis-zero-bot/ralph-presets
cd ralph-presets

# Run research task
ralph run -c ralph.yml -H presets/research.yml -p "tasks/ecology/climate/PROMPT.md"

# Run documentation task
ralph run -c ralph.yml -H presets/docs.yml -p "tasks/hardware/housing/PROMPT.md"
```

## Project Structure

```
ralph-presets/
├── README.md                    # This file
├── ralph.yml                   # Main config
├── presets/                     # Ralph preset configs
│   ├── feature.yml            # Feature development
│   ├── research.yml           # Research workflows
│   ├── documentation.yml       # Doc creation
│   ├── spec-driven.yml        # Specification-first
│   ├── debug.yml              # Debugging
│   └── minimal/               # Minimal configs
├── tasks/                      # Task prompts (30+ categories)
│   ├── ecology/              # Environmental systems
│   │   ├── climate/
│   │   ├── biodiversity/
│   │   ├── ecosystem-restoration/
│   │   ├── impact-monitoring/
│   │   └── land-stewardship/
│   ├── hardware/               # Physical infrastructure
│   │   ├── housing/
│   │   ├── water/
│   │   ├── energy/
│   │   ├── food-permaculture/
│   │   ├── waste/
│   │   ├── transportation/
│   │   └── building/
│   ├── human-systems/          # Social systems
│   │   ├── governance/
│   │   ├── education/
│   │   ├── health/
│   │   ├── culture/
│   │   └── roles/
│   ├── economy/               # Economic systems
│   │   ├── currency/
│   │   ├── investment/
│   │   └── ownership/
│   ├── software/              # Technology
│   │   ├── ai-ml/
│   │   ├── connectivity/
│   │   ├── data/
│   │   └── blockchain/
│   ├── master-planning/        # Planning
│   │   ├── design-principles/
│   │   └── zoning/
│   ├── governance/             # Decision-making
│   │   ├── decision-making/
│   │   └── legal/
│   └── community-building/      # Community ops
│       ├── onboarding/
│       └── events/
├── projects/                    # Project templates
│   ├── tribes-platform/
│   ├── biozones/
│   ├── agency/
│   ├── education/
│   ├── marketing/
│   ├── real-estate/
│   ├── ambassador/
│   └── regen-week/
└── docs/                      # Generated documentation
```

## Task Categories

### ECOLOGY (5 subcategories)
- Climate & Weather Systems
- Biodiversity & Species
- Ecosystem Restoration
- Impact Monitoring
- Land Stewardship

### HARDWARE (8 subcategories)
- Housing Solutions
- Building Construction
- Water Systems
- Food & Permaculture
- Energy Solutions
- Air Quality
- Waste Management
- Transportation

### HUMAN SYSTEMS (10+ subcategories)
- Governance
- Education
- Health & Wellness
- Culture & Art
- Roles & Responsibilities
- Legal Structures
- Security
- Operations

### ECONOMY (6 subcategories)
- Currency & Exchange
- Financial Management
- Trade Systems
- Investment Models
- Ownership Structures
- Land Purchase

### SOFTWARE (9 subcategories)
- Connectivity
- Applications
- Data Systems
- AI & ML
- Robotics
- IoT Sensors
- 3D Mapping
- Blockchain
- Gamification

## Ralph Presets

### Core Workflows
| Preset | Purpose |
|--------|---------|
| `research.yml` | Investigation tasks |
| `documentation.yml` | Creating guides |
| `feature.yml` | Implementation |
| `spec-driven.yml` | Specification-first |

### Specialized
| Preset | Purpose |
|--------|---------|
| `debug.yml` | Problem solving |
| `gap-analysis.yml` | Framework comparison |
| `incident-response.yml` | Crisis management |

## Usage Examples

```bash
# Research climate solutions
ralph run -c ralph.yml -H presets/research.yml -p "tasks/ecology/climate/PROMPT.md"

# Document housing solutions
ralph run -c ralph.yml -H presets/documentation.yml -p "tasks/hardware/housing/PROMPT.md"

# Define governance specs
ralph run -c ralph.yml -H presets/spec-driven.yml -p "tasks/governance/decision-making/PROMPT.md"

# Process biodiversity data
ralph run -c ralph.yml -H presets/research.yml -p "tasks/ecology/biodiversity/PROMPT.md"
```

## Contributing

1. Fork repository
2. Add task PROMPT.md to appropriate category
3. Test with Ralph CLI
4. Submit PR

## References
- Regen Tribe Framework calls
- Miro boards (linked in tasks)
- Service provider applications
- Community discussions
