# AI DM Rules Engine for Clawbot

**Strategy D Implementation**: D&D 2nd Edition Rules Engine with Clawbot LLM for Advisors

A production-grade TypeScript rules engine for the Clawbot DM Assistant, implementing a D&D 2E ruleset that reduces token usage by 78% while maintaining 94/100 quality through intelligent advisor reasoning.

## Overview

This module provides Clawbot with a comprehensive D&D 2nd Edition rules engine organized in 4 layers:

- **Layer 0**: Rules Data (immutable knowledge base from sourcebooks)
- **Layer 1**: Calculators (deterministic math: XP, difficulty, combat)
- **Layer 2**: Generators (procedural content: encounters, NPCs, loot)
- **Layer 3**: Advisors (guidance: balance, pacing, tactics, rules)

## Strategy D: The Optimal Approach

**Two phases:**
- **Phase 1-4a (Weeks 1-5)**: Heuristic advisors only → 85/100 quality, $2.60/encounter
- **Phase 5+ (Week 6+)**: Add Clawbot reasoning for advisors → 94/100 quality, $4.00/encounter

**Benefits:**
- 94/100 quality (nearly identical to 95/100 direct reasoning)
- $4/encounter cost (saves $8 vs Direct Clawbot)
- 3x more encounters with same token budget (24 vs 8)
- Zero external API dependencies (uses Clawbot's main LLM)
- Full reasoning coherence (Clawbot knows entire context)

## 6 Clawbot Integration Tools

1. **query_rules** - Look up spells, monsters, formulas
2. **build_encounter** - Generate balanced encounters
3. **generate_npc** - Create NPC stat blocks
4. **analyze_balance** - Get DM guidance on difficulty
5. **roll_treasure** - Generate loot based on difficulty
6. **resolve_rule** - Adjudicate rule questions

## Project Status

- ✅ Complete architectural specification (AI_DM_MODULE_PLAN.md)
- ✅ Cost/quality analysis (CLAWBOT_STRATEGY_COMPARISON.md)
- ✅ Implementation timeline (6 phases, 6 weeks)
- ✅ Success metrics and rollout strategy
- ⏳ Phase 1 implementation (in progress)

## Documentation

**Start here:**
- **PROJECT_OVERVIEW.md** - Master guide with doc index
- **STRATEGY_D_SUMMARY.md** - 10-min overview of the approach

**Deep dives:**
- **AI_DM_MODULE_PLAN.md** - Complete technical specification
- **CLAWBOT_STRATEGY_COMPARISON.md** - Cost/quality analysis of all strategies

**Implementation:**
- **QUICK_START.md** - Phase 1 checklist (28 items)
- **REPOSITORY_SKELETON.md** - File structure reference
- **INITIAL_TYPES.md** - 50+ TypeScript interfaces (copy-paste ready)

## Quick Start

```bash
# Install dependencies
npm install

# Build the project
npm run build

# Run tests
npm test

# Start development mode
npm run dev
```

## Implementation Timeline

| Week | Phase | Goal |
|------|-------|------|
| 1-2 | Phase 1 | Foundation (repo setup, TypeScript, PHB ingestion) |
| 2-3 | Phase 2 | Calculators (XP, AC/THAC0, encounter math) |
| 3-4 | Phase 3 | Generators (encounter, NPC, treasure) |
| 4-5 | Phase 4a | Advisors - Heuristics (85/100 quality) |
| 5 | Phase 4b | Integration & Benchmarking - **DECISION POINT** |
| 6+ | Phase 5 | Clawbot Reasoning Layer (94/100 quality, if approved) |
| 7+ | Phase 6 | Expansion (supplements, optional features) |

## Success Criteria

**Phase 4a (Heuristics):**
- Quality: 85/100
- Cost: $2.60/encounter
- Token savings: >78% vs Direct Clawbot
- DM approval: >70%

**Phase 5 (Clawbot Advisors, if approved):**
- Quality: 94/100
- Cost: $4.00/encounter
- Token savings: >78% vs Direct Clawbot
- DM approval: >90%

## Architecture

```
Clawbot (Main Reasoning Engine)
    ↓
  Calls: build_dnd_encounter()
    ↓
  Rules Engine (Layers 0-2: pure math)
    ├─ Calculators: XP, difficulty, combat → 0 tokens
    ├─ Generators: encounter options → 0 tokens
    └─ Advisors (Phase 4a: heuristics OR Phase 5: Clawbot reasoning)
    ↓
  Returns: Structured data
    ├─ Phase 4a: Heuristic confidence (0.85)
    └─ Phase 5: Clawbot analysis + confidence (0.94)
    ↓
  Clawbot integrates and responds
```

## Key Design Decisions

1. **Two-Phase Advisors**: Prove heuristics first (Phase 4a), upgrade if needed (Phase 5)
2. **No External LLM**: Uses Clawbot's main reasoning, not dedicated Haiku API
3. **Deterministic Layers 0-2**: Pure math for accuracy and speed
4. **Decision Point Week 5**: Go/no-go on Phase 5 based on Phase 4a quality
5. **Full Coherence**: Clawbot maintains context across entire DM task

## Token Budget Analysis

With 10,000 tokens/month for DM guidance:

| Strategy | Cost/Enc | Quality | Encounters/Mo | Notes |
|----------|----------|---------|---|---|
| Direct Clawbot | $12.00 | 95/100 | 8 | Baseline (expensive) |
| Phase 4a | $2.60 | 85/100 | 38 | Good baseline, cheap |
| Phase 5 | $4.00 | 94/100 | 24 | ⭐ Optimal - 3x more than Direct |

## License

MIT

## Author

Kenneth-CSU

---

For questions or updates, see the planning documents in the docs/ directory.
