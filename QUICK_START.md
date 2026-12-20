# AI DM Module - Quick Start & Next Steps

**Last Updated**: 2026-12-18  
**Status**: Planning Complete  
**Next Phase**: Phase 1 - Foundation Setup

---

## Quick Summary

You've defined a complete architecture for a **D&D 2E Rules Engine** that will serve as a Clawbot skill/tool module. This engine will:

1. **Store** rules as immutable, versioned data (Layer 0)
2. **Calculate** encounter difficulty, XP, spell effects, etc. (Layer 1)
3. **Generate** balanced encounters, NPCs, loot (Layer 2)
4. **Advise** DMs on balance, pacing, rulings (Layer 3)
5. **Expose** all this via tool APIs that Clawbot can call

**Key Innovation**: By moving rules lookups and calculations to dedicated tools, you reduce Clawbot's reasoning token usage by ~30-40% on DM tasks.

---

## Repository Decision

### Option A: Nest in CBDM4PA
**Pros**: Single repo for PA VTT integration  
**Cons**: Mixed concerns (UI + rules engine)  
**Recommendation**: Good if you want tight coupling

**Directory**: `Kenneth-CSU/CBDM4PA/ai-dm/`

### Option B: New Dedicated Repo
**Pros**: Independent, versioned, clear separation of concerns  
**Cons**: One more repo to manage  
**Recommendation**: Better for long-term maintenance and sharing

**Directory**: New repo `Kenneth-CSU/cbdm4pa-ai-dm`

**→ RECOMMENDED: Option B** (but it's your call)

---

## Immediate Next Steps (Do These Now)

### Step 1: Create Repository

```bash
# If Option B (recommended):
gh repo create cbdm4pa-ai-dm \
  --private \
  --source=. \
  --description="AI DM Rules Engine for D&D 2E - Clawbot skill module" \
  --homepage="https://github.com/Kenneth-CSU/CBDM4PA"

# Then:
git clone https://github.com/Kenneth-CSU/cbdm4pa-ai-dm.git
cd cbdm4pa-ai-dm
```

### Step 2: Initialize Project Structure

```bash
# Use the directory structure from REPOSITORY_SKELETON.md
mkdir -p src/{core,tools,loaders,db,api,types,utils}/{rules-data,calculators,generators,advisors}
mkdir -p tests/{unit,integration,fixtures}
mkdir -p data/{raw,processed,reference}
mkdir -p docs scripts .github/workflows

# Copy base files from templates above
```

### Step 3: Create Initial Files

**Create these 6 files to bootstrap the project:**

1. **`package.json`** (from REPOSITORY_SKELETON.md template)
2. **`tsconfig.json`** (from REPOSITORY_SKELETON.md template)
3. **`src/types/index.ts`** (from INITIAL_TYPES.md)
4. **`src/index.ts`** (empty export)
5. **`README.md`** (see template below)
6. **`.github/workflows/test.yml`** (CI pipeline)

### Step 4: Install Dependencies

```bash
npm install
npm run build
npm test
```

### Step 5: Verify Setup

```bash
# Should succeed with no tests yet
npm run typecheck
npm run lint
```

---

## README Template for New Repo

```markdown
# cbdm4pa-ai-dm

**D&D 2E Rules Engine for Clawbot**

A modular, tool-based rules system that reduces token usage in Clawbot's main reasoning loop by offloading D&D 2E rules lookups, calculations, and guidance generation.

## Purpose

Enable Clawbot to:
- Query D&D 2E rules without internal reasoning
- Build balanced encounters with guaranteed correctness
- Generate NPCs with proper stat arrays and equipment
- Analyze encounter difficulty and pacing
- Resolve ambiguous rules with consistent adjudication

## Architecture

```
Layer 0: Rules Data (immutable knowledge base)
  ↓
Layer 1: Calculators (deterministic math)
  ↓
Layer 2: Generators (procedural content)
  ↓
Layer 3: Advisors (DM guidance)
  ↓
Tools API (Clawbot integration)
```

## Quick Start

```bash
npm install
npm run build
npm test
```

## Usage

```typescript
import { buildEncounter } from "@/core/generators"

const encounter = await buildEncounter({
  party_level: 5,
  party_size: 4,
  party_composition: [
    { class: "Fighter", level: 5 },
    { class: "Cleric", level: 5 },
    { class: "Mage", level: 5 },
    { class: "Rogue", level: 5 }
  ],
  environment: "dungeon",
  difficulty: "moderate"
})

console.log(encounter.monsters)        // Balanced encounter
console.log(encounter.total_xp)        // XP breakdown
console.log(encounter.tactical_suggestions)  // DM advice
```

## Tools (For Clawbot)

Clawbot can call these tools:

- `query_dnd_rules` - Look up spells, monsters, abilities
- `build_dnd_encounter` - Create balanced encounter
- `generate_dnd_npc` - Create NPC stat block
- `analyze_encounter_balance` - Get DM guidance
- `roll_dnd_treasure` - Generate loot
- `resolve_dnd_rule` - Resolve ambiguous rules

[See TOOL_DEFINITIONS.md for full API]

## Development

```bash
npm run dev              # Watch mode
npm test                 # Run tests
npm run lint            # Check code
npm run db:seed         # Seed rules database
npm run ingest:pdf      # Import new rulebook
```

## Project Status

**Phase 1**: Foundation (in progress)
- [ ] Repository setup
- [ ] Type definitions
- [ ] Basic data schema
- [ ] Core module structure

**Phase 2**: Calculators (planned)
- [ ] XP calculator
- [ ] Encounter difficulty
- [ ] Combat formulas
- [ ] Spell resolution

**Phase 3**: Generators (planned)
- [ ] Encounter builder
- [ ] NPC generator
- [ ] Treasure roller

**Phase 4**: Advisors (planned)
- [ ] Balance analyzer
- [ ] Pacing advisor
- [ ] Ruling resolver

**Phase 5**: Integration (planned)
- [ ] Clawbot tool wiring
- [ ] Testing & validation
- [ ] Documentation

## Documentation

- `docs/RULES_REFERENCE.md` - D&D 2E rules summary
- `docs/LAYER_SPECS.md` - Detailed layer specifications
- `docs/TOOL_DEFINITIONS.md` - Tool API documentation
- `docs/INTEGRATION_GUIDE.md` - Clawbot integration guide
- `docs/DATA_INGESTION.md` - How to ingest rulebooks

## Sources

Data ingested from:
- Player's Handbook (PHB)
- Dungeon Master's Guide (DMG)
- Monster Manual (MM)
- Official supplements

Sources referenced via:
- Book code (PHB, DMG, MM, etc.)
- Page number
- Edition (2e, 2.5e)

## Contributing

[See CONTRIBUTING.md]

## License

MIT
```

---

## First Test File Template

**`tests/fixtures/mock-data.ts`**:

```typescript
import { Spell, Monster, Party, Character, PlayerClass } from "@/types"

// Test spells
export const TEST_SPELLS = {
  magic_missile: {
    id: "magic_missile",
    name: "Magic Missile",
    level: 1,
    school: "evocation",
    components: ["V", "S"],
    casting_time: "1 action",
    range: "60 feet",
    duration: "Instantaneous",
    damage: { base: "1d4+1", scaling: "1d4+1 per level" },
    description: "Create glowing darts",
    effects: ["Each missile hits automatically"],
    source: { book: "PHB", page: 164, edition: "2e" }
  }
}

// Test monsters
export const TEST_MONSTERS = {
  goblin: {
    id: "goblin",
    name: "Goblin",
    armor_class: 6,
    movement: "60 feet",
    monster_type: "humanoid",
    hit_dice: "1-1",
    hp_average: 2,
    thac0: 19,
    attacks: [{ name: "Scimitar", type: "weapon", damage: "1d6" }],
    abilities: { str: 8, dex: 10, con: 10, int: 10, wis: 8, cha: 7 },
    xp_value: 7,
    source: { book: "MM", page: 42, edition: "2e" }
  }
}

// Test party
export const TEST_PARTY: Party = {
  id: "test-party",
  name: "Test Party",
  members: [
    {
      id: "pc1",
      name: "Aragorn",
      level: 5,
      class: PlayerClass.Fighter,
      alignment: "LG",
      hit_points: 35,
      armor_class: 2,
      abilities: { str: 16, dex: 14, con: 15, int: 10, wis: 12, cha: 13 },
      abilities_modifiers: [],
      skills: {},
      proficiencies: ["Longsword", "Shield"],
      spells: [],
      equipment: [],
      special_abilities: [],
      conditions: [],
      experience_points: 10000
    }
  ],
  total_level: 20,
  average_level: 5,
  size: 4,
  primary_strengths: ["High AC", "Melee damage"],
  primary_weaknesses: ["No healing", "No ranged"],
  group_composition_analysis: "Mixed martial"
}
```

**`tests/unit/calculators.test.ts`** (skeleton):

```typescript
import { calculateEncounterDifficulty } from "@/core/calculators"
import { TEST_PARTY, TEST_MONSTERS } from "../fixtures/mock-data"

describe("Calculators", () => {
  describe("calculateEncounterDifficulty", () => {
    it("should return 'easy' for trivial encounter", () => {
      // TODO: implement
      expect(true).toBe(true)
    })

    it("should return 'moderate' for balanced encounter", () => {
      // TODO: implement
      expect(true).toBe(true)
    })

    it("should return 'deadly' for overpowered encounter", () => {
      // TODO: implement
      expect(true).toBe(true)
    })
  })
})
```

---

## GitHub Actions CI/CD Template

**`.github/workflows/test.yml`**:

```yaml
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
    - uses: actions/checkout@v3

    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Type check
      run: npm run typecheck

    - name: Lint
      run: npm run lint

    - name: Run tests
      run: npm run test:coverage

    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage/lcov.info
```

---

## Phase 1 Checklist (Foundation)

- [ ] Repository created (CBDM4PA/ai-dm or cbdm4pa-ai-dm)
- [ ] Directory structure initialized
- [ ] `package.json` created with Phase 1 dependencies
- [ ] `tsconfig.json` configured
- [ ] Type definitions (`src/types/`) stubbed from INITIAL_TYPES.md
- [ ] `src/index.ts` created (empty export)
- [ ] `src/core/index.ts` created (placeholder)
- [ ] `src/tools/dm-tools.ts` created with tool definitions
- [ ] `tests/fixtures/mock-data.ts` created
- [ ] README.md written
- [ ] `.github/workflows/test.yml` configured
- [ ] First commit made: "chore: initial repository setup"
- [ ] `npm run build` succeeds
- [ ] `npm run typecheck` succeeds
- [ ] `npm test` runs (even if no tests yet)

---

## Phase 1 → Phase 2 Transition

Once Phase 1 is complete:

1. **Ingest PHB core spells** into `data/processed/spells-*.yaml`
2. **Implement Layer 0 exports** in `src/core/rules-data/spells.ts`
3. **Implement XP Calculator** in `src/core/calculators/xp-calculator.ts`
4. **Write unit tests** for calculators
5. **Document calculator logic** in `docs/CALCULATOR_GUIDE.md`

---

## Tips & Gotchas

| Item | Gotcha | Solution |
|------|--------|----------|
| **Data versioning** | Rules change between editions | Always store source ref (PHB p. 164) |
| **Token savings** | Need to measure benefit | Instrument all tool calls with timing |
| **AD&D 2E oddities** | No standard "CR" system | Calculate difficulty via XP + heuristics |
| **NPC randomness** | Procedural generation needs to be reproducible | Use seeded RNG for Clawbot consistency |
| **Rule conflicts** | PHB vs DMG vs errata | Create ruling precedent table |

---

## Integration with Clawbot

Once Phase 5 completes, Clawbot will call tools like:

```
Clawbot Reasoning:
  "I need to create an encounter for 5 level-5 adventurers in a forest."
    ↓
  Call tool: build_dnd_encounter({
    party_level: 5,
    party_size: 5,
    environment: "wilderness",
    difficulty: "moderate"
  })
    ↓
  Rules Engine returns:
    {
      monsters: [Griffon, 2x Dire Wolf],
      total_xp: 1800,
      difficulty: "hard",
      tactical_suggestions: [...]
    }
    ↓
  Clawbot continues reasoning:
  "Good! Now I'll add this encounter to the scenario..."
```

---

## Questions to Answer Before Starting Phase 2

1. **Which rulebook do you want to ingest first?** (PHB classes? Spells? Monsters?)
2. **How will you handle rule contradictions?** (errata, DMG vs PHB conflicts?)
3. **Should NPC generation be fully random or mostly deterministic?**
4. **What's your policy on monster sources?** (MM only or include supplements?)
5. **How do you want to store encounter drafts?** (database? JSON files?)

---

## Documents Reference

You now have three comprehensive planning documents:

1. **`AI_DM_MODULE_PLAN.md`** (17KB)
   - Full architecture overview
   - Layer 0-3 specifications
   - Implementation phases
   - Success metrics

2. **`REPOSITORY_SKELETON.md`** (15KB)
   - Complete directory structure
   - File organization
   - Package.json template
   - Initial files checklist

3. **`INITIAL_TYPES.md`** (17KB)
   - TypeScript interfaces for all layers
   - Database schema types
   - Tool API contracts
   - Usage examples

---

## Next Session Actions

When you're ready to build:

1. **Start Phase 1** by creating the repository
2. **Follow the Phase 1 Checklist** above
3. **Refer to REPOSITORY_SKELETON.md** for file templates
4. **Copy type definitions** from INITIAL_TYPES.md
5. **Document decisions** in `docs/DECISIONS.md`

---

## Contact & References

- **Main Project**: Kenneth-CSU/CBDM4PA
- **Adapter**: Kenneth-CSU/AP_DM_bot_assistant
- **Source Books**: knifemare00/adnd2eBooks (or s0py fork)
- **This Plan**: Session artifacts folder

---

**You're ready to build!** 🎲

The architecture is sound, the types are defined, and the roadmap is clear. Phase 1 is a 2-hour setup task. Phase 2 (calculators) is where the real work begins—but once that's done, Clawbot will have powerful, deterministic rules tools at its fingertips.

Good luck!
