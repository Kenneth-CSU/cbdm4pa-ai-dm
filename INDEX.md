# AI DM Module - Project Planning Index

**Date**: 2026-12-18  
**Project**: Build D&D 2E Rules Engine for Clawbot (Kenneth-CSU/CBDM4PA)  
**Status**: Planning Complete ✅

---

## 📋 Planning Documents (Read in This Order)

### 1. **AI_DM_MODULE_PLAN.md** (17KB) - START HERE
**Purpose**: Complete architectural vision and specification  
**Contains**:
- Project overview & mission
- 4-layer architecture (Rules Data → Calculators → Generators → Advisors)
- Detailed specifications for each layer
- Data ingestion pipeline
- 6 core tools for Clawbot
- 6-phase implementation roadmap
- Success metrics
- Challenges & solutions

**→ Read this to understand WHAT you're building**

---

### 2. **REPOSITORY_SKELETON.md** (15KB) - Structure
**Purpose**: Complete directory structure and file organization  
**Contains**:
- Full directory tree with 70+ files/folders
- File descriptions and purposes
- package.json template
- tsconfig.json template
- Initial files checklist
- Directory creation commands

**→ Read this to understand WHERE to put things**

---

### 3. **INITIAL_TYPES.md** (17KB) - Interfaces
**Purpose**: Complete TypeScript type definitions  
**Contains**:
- 7 sets of interfaces (Common, Rules, Encounter, Character, Tools, DB, Schema)
- 50+ type definitions with full documentation
- Usage examples
- Validation helpers
- Database entity types

**→ Copy-paste these into `src/types/`**

---

### 4. **QUICK_START.md** (13KB) - Implementation
**Purpose**: Immediate next steps and Phase 1 checklist  
**Contains**:
- Repository decision (Option A vs B, **B recommended**)
- Immediate next steps (5 steps)
- README template
- First test file templates
- GitHub Actions CI/CD template
- Phase 1 checklist (28 items)
- Phase 1→2 transition guide
- Tips & gotchas

**→ Follow this to actually BUILD Phase 1**

---

## 🏗️ Architecture at a Glance

```
AI DM Rules Engine
│
├─ Layer 0: Rules Data (Knowledge Base)
│  └─ Immutable, versioned rules facts from D&D 2E sourcebooks
│
├─ Layer 1: Calculators (Deterministic Math)
│  ├─ XP calculator (monster value)
│  ├─ Difficulty calculator (encounter balance)
│  ├─ Combat calculator (THAC0, AC, initiative)
│  └─ Spell resolver (damage, effects, saves)
│
├─ Layer 2: Generators (Procedural Content)
│  ├─ Encounter builder (balanced monsters + tactics)
│  ├─ NPC generator (stat arrays + personality)
│  ├─ Treasure roller (loot tables)
│  └─ Dungeon generator (rooms + encounters)
│
└─ Layer 3: Advisors (DM Guidance)
   ├─ Balance advisor (difficulty assessment)
   ├─ Pacing advisor (round/duration estimates)
   ├─ Ruling advisor (rule ambiguity resolution)
   └─ Narrative advisor (story pacing)

         ↓↓↓ CLAWBOT INTEGRATION ↓↓↓

6 Tools Exposed to Clawbot:
  • query_dnd_rules
  • build_dnd_encounter
  • generate_dnd_npc
  • analyze_encounter_balance
  • roll_dnd_treasure
  • resolve_dnd_rule
```

---

## 📊 Key Statistics

| Aspect | Value |
|--------|-------|
| **Total Documentation** | ~62 KB |
| **TypeScript Interfaces** | 50+ |
| **Tool Definitions** | 6 |
| **Implementation Phases** | 6 |
| **Data Layers** | 4 |
| **Core Calculators** | 5 |
| **Core Generators** | 4 |
| **Core Advisors** | 4 |
| **Directory Folders** | 70+ |
| **Estimated Token Savings** | 30-40% on DM tasks |

---

## 🎯 Why This Architecture?

### Problem: Clawbot Reasoning Overhead
- Clawbot burns tokens doing math (encounter balancing, XP calculation)
- Clawbot reasons about rules it should just look up
- Each DM task costs 2-3x more tokens than necessary

### Solution: Rules Engine as Tools
- Move rules lookups → Layer 0 (instant, no reasoning)
- Move math → Calculators (deterministic, testable)
- Move generation → Generators (procedural, balanced)
- Move guidance → Advisors (heuristic-based, not reasoning)
- Clawbot calls these as tools (single tool call per operation)

### Result
✅ **30-40% token savings** on DM tasks  
✅ **100% rules accuracy** (no reasoning errors)  
✅ **Reproducible results** (seed-based, testable)  
✅ **Faster execution** (no reasoning time)  

---

## 🚀 Implementation Timeline

| Phase | Duration | Goal | Status |
|-------|----------|------|--------|
| **1: Foundation** | 1-2 weeks | Repo setup + basic data | Planning |
| **2: Calculators** | 1-2 weeks | XP, difficulty, combat math | Planning |
| **3: Generators** | 1-2 weeks | Encounter, NPC, loot builders | Planning |
| **4: Advisors** | 1-2 weeks | Balance, pacing, ruling guidance | Planning |
| **5: Integration** | 1 week | Wire to Clawbot + validate | Planning |
| **6: Expansion** | Ongoing | Supplements, advanced features | Planning |
| | **~8 weeks** | **Full implementation** | |

---

## 📝 Phase 1 Deliverables (Immediate)

```
cbdm4pa-ai-dm/
├── src/
│   ├── types/              ← COPY from INITIAL_TYPES.md
│   ├── core/               ← Placeholder structure
│   ├── tools/
│   │   └── dm-tools.ts     ← Tool definitions
│   └── index.ts
├── tests/
│   └── fixtures/
│       └── mock-data.ts
├── docs/
│   ├── RULES_REFERENCE.md
│   └── TOOL_DEFINITIONS.md
├── package.json            ← COPY from REPOSITORY_SKELETON.md
├── tsconfig.json           ← COPY from REPOSITORY_SKELETON.md
├── README.md               ← COPY from QUICK_START.md
└── .github/workflows/
    └── test.yml            ← COPY from QUICK_START.md
```

**All templates provided—just copy & adapt.**

---

## 🔧 Tools You'll Need

**Required**:
- Node.js 18+ (npm)
- TypeScript 5+
- Jest (testing)
- ESLint + Prettier (code quality)

**Optional**:
- PostgreSQL (rules database)
- Redis (caching)
- Docker (containerization)
- PDFKit (rule book parsing)

**All specified in package.json template.**

---

## 📚 Data Sources

**D&D 2nd Edition Books** (available locally):
- Player's Handbook (PHB)
- Dungeon Master's Guide (DMG)
- Monster Manual (MM)
- Official supplements (UA, Planescape, Dragonlance, etc.)

**Data Ingestion**:
- Phase 1: Manual entry of core 50-100 spells/monsters
- Phase 2+: Automated PDF parser for supplements

**Version Control**: All rules stored as YAML in git

---

## ❓ Common Questions

**Q: Should I create a new repo or nest in CBDM4PA?**  
A: **New repo (Option B)** recommended. Cleaner separation of concerns. Can be integrated later via npm link or private package.

**Q: How long will Phase 1 take?**  
A: **2-3 hours** if you follow the templates. All scaffolding is provided.

**Q: Do I need a database for Phase 1?**  
A: No. Start with YAML files. Add database in Phase 2 if needed.

**Q: Can I use this without Clawbot?**  
A: Yes! It's a standalone rules engine. The tools API is just the integration layer.

**Q: How do I handle rule ambiguities?**  
A: Store in RulingPrecedent table. Clawbot can query these for consistency.

**Q: Should I seed all monster stats manually?**  
A: Start with 10-20 common ones (manual entry). Then build PDF parser for the rest.

---

## 🎓 Learning Resources in These Docs

**If you want to understand...**

**D&D 2E Math**:
- See: AI_DM_MODULE_PLAN.md § 3.2 (Calculators)
- Example: AC/THAC0 formula, XP calculation

**Data Schema**:
- See: INITIAL_TYPES.md § 2 (Rules Types)
- Example: Spell interface, Monster interface

**Tool API Contract**:
- See: AI_DM_MODULE_PLAN.md § 5 (Tool API)
- Example: Tool definitions with parameters & returns

**Directory Layout**:
- See: REPOSITORY_SKELETON.md (full tree)
- Example: Where each module goes

**Getting Started**:
- See: QUICK_START.md (checklist)
- Example: First 5 steps to bootstrap project

---

## 🔗 Integration Points

**With Clawbot**:
- Calls tools via tool-calling API
- Receives structured JSON responses
- Saves token budget on reasoning

**With AP_DM_bot_assistant**:
- Rules engine provides stat blocks & encounter data
- Adapter transforms into PlanarAlly API calls
- VTT gets properly balanced, structured content

**With CBDM4PA**:
- UI calls rules engine for guidance
- Displays encounter recommendations
- Stores DM decisions for history

---

## ✅ Success Criteria

**After Phase 1 (Completion)**:
- [ ] Repository initialized with full scaffolding
- [ ] TypeScript compiles without errors
- [ ] Tests pass (even if empty)
- [ ] All types defined
- [ ] CI/CD pipeline working
- [ ] README + setup documentation complete

**After Phase 2 (Calculators)**:
- [ ] XP calculator 100% accurate
- [ ] Encounter difficulty estimator within ±1 tier
- [ ] Combat math (THAC0, AC, damage) verified
- [ ] 90%+ unit test coverage

**After Phase 5 (Full Integration)**:
- [ ] Clawbot can call all 6 tools without error
- [ ] Token savings benchmarked at 30-40%
- [ ] 95%+ rules accuracy (checked vs source books)
- [ ] DM approval rate >80% for generated content

---

## 📞 Help & Support

**If you get stuck**:

1. **Check the docs** (REPOSITORY_SKELETON.md has copy-paste templates)
2. **Review types** (INITIAL_TYPES.md has examples for every interface)
3. **Follow the checklist** (QUICK_START.md Phase 1 checklist)
4. **Look at similar projects** (AP_DM_bot_assistant is a good reference)

**Common issues & solutions**:
- See: QUICK_START.md § "Tips & Gotchas"
- See: AI_DM_MODULE_PLAN.md § 8 (Known Challenges)

---

## 🎲 Ready to Build?

1. **Read** AI_DM_MODULE_PLAN.md (understand the vision)
2. **Review** REPOSITORY_SKELETON.md (understand structure)
3. **Copy** INITIAL_TYPES.md interfaces into your project
4. **Follow** QUICK_START.md checklist (execute Phase 1)
5. **Build** with confidence (all templates provided)

**Estimated time to functional Phase 1**: 2-3 hours  
**Estimated time to full implementation**: 8-12 weeks (at 5 hrs/week)

---

## 📄 Document Files

```
Session Artifacts:
  └─ files/
      ├─ AI_DM_MODULE_PLAN.md         ← Architecture & spec
      ├─ REPOSITORY_SKELETON.md       ← Directory structure
      ├─ INITIAL_TYPES.md             ← TypeScript interfaces
      ├─ QUICK_START.md               ← Implementation guide
      └─ INDEX.md                     ← You are here
```

**All files are in**: `/root/.copilot/session-state/de41a19dc9124e248df7b34887de6290/files/`

---

## 🚁 TL;DR

**What**: Build D&D 2E Rules Engine for Clawbot  
**Why**: Save 30-40% tokens on DM reasoning tasks  
**How**: 4-layer architecture (Data → Calc → Gen → Advise) + 6 tools  
**When**: 2-3 hours Phase 1, then 1-2 weeks per phase  
**Where**: New repo `cbdm4pa-ai-dm` (Option B recommended)  

**Everything you need is in these 4 documents.**

**→ Start with QUICK_START.md. Begin Phase 1. 🎲**

---

**Last updated**: 2026-12-18  
**Next review**: After Phase 1 completion
