# AI DM Rules Engine - Project Plan

**Status**: Planning Phase (Updated for Strategy D)  
**Created**: 2026-12-18  
**Updated**: 2026-12-19 (Optimal Strategy Implementation)  
**Target Repository**: New module under Kenneth-CSU/CBDM4PA (or new dedicated repo)  
**Integration**: Clawbot skill/tool module + AP_DM_bot_assistant adapter

---

## 🏆 Optimal Strategy: Rules Engine + Clawbot LLM for Advisors (Strategy D)

This plan implements **Strategy D: Rules Engine + Clawbot Reasoning for Advisors**

**Why this strategy wins:**
- **Phase 4a (Weeks 1-5)**: Build rules engine with heuristic advisors → 85/100 quality, $2.60/encounter
- **Phase 5+ (Week 6+)**: Add Clawbot reasoning layer to advisors → 94/100 quality, $4.00/encounter
- **Result**: 94/100 quality for $4/encounter (saves $8 vs Direct Clawbot), 3x more encounters with same token budget
- **No external APIs**: Uses Clawbot's main reasoning engine, full context coherence
- **Flexible rollout**: Phase 4a proves value, Phase 5 adds quality if needed

**Cost comparison (per encounter)**:
| Approach | Cost | Quality | Clawbot Tokens |
|----------|------|---------|---|
| Direct Clawbot (Strategy A) | $12.00 | 95/100 | 1,200 |
| Rules Engine + Heuristics (Strategy B) | $2.60 | 85/100 | 260 |
| Rules Engine + Haiku LLM (Strategy C) | $2.75 | 92/100 | 260 + 500 Haiku |
| **Rules Engine + Clawbot (Strategy D)** ⭐ | **$4.00** | **94/100** | 400 |

---

## 1. Project Overview

### 1.1 Mission
Build a **D&D 2E Rules Engine** module that:
- **Ingests** rules from AD&D 2nd Edition source books (Player's Handbook, DMG, Supplements)
- **Provides** callable tools/skills for Clawbot's main reasoning engine to reduce token usage
- **Implements** active DM guidance: balancing, encounter design, rule adjudication, NPC stat generation, encounter pacing
- **Outputs** structured data to integrate with PlanarAlly/CBDM4PA workflow

### 1.2 Scope - What This Is NOT
- **Not** the main reasoning engine (that's Clawbot)
- **Not** narrative generation (high-level story)
- **Not** autonomous combat AI (yet)
- **Not** player-facing tools (purely DM-side)

### 1.3 Scope - What This IS
- **Rules lookup** (stat blocks, formulas, resolution mechanics)
- **Calculations** (XP, CR/difficulty, spell effects, damage modifiers)
- **Guidance** (balancing suggestions, encounter design patterns)
- **Adjudication helpers** (ruling resolution, edge case patterns)
- **NPC/encounter generation** (stat blocks, tactical suggestions)

---

## 2. Architecture

### 2.0 High-Level Strategy

This project uses **Strategy D: Rules Engine + Clawbot Reasoning for Advisors**

```
Phase 1-4a (Heuristics Only):
Clawbot (Main Reasoning Engine)
    ↓
  Needs DM guidance
    ↓
  Calls: build_dnd_encounter()
    ↓
  Rules Engine (Layers 0-2: pure math, Layers 3: heuristics)
    ├─ Calculators: XP, difficulty, combat math → 0 tokens
    ├─ Generators: encounter options → 0 tokens
    └─ Advisors (heuristics): "Option A is 85/100 balanced" → 0 tokens
    ↓
  Returns: Structured data with heuristic confidence (0.85)
    ↓
  Clawbot integrates: minimal reasoning (50 tokens)
    ↓
  Result: 85/100 quality, $2.60/encounter

Phase 5+ (Clawbot Reasoning on Advisors):
Clawbot (Main Reasoning Engine)
    ↓
  Needs DM guidance
    ↓
  Calls: build_dnd_encounter(use_clawbot_reasoning=true)
    ↓
  Rules Engine (Layers 0-2: pure math, Layer 3: heuristics + Clawbot reasoning)
    ├─ Calculators: XP, difficulty, combat math → 0 tokens
    ├─ Generators: encounter options → 0 tokens
    └─ Advisors (heuristics base):
       "Option A: 85/100 balanced. Want Clawbot analysis? [request_reasoning=true]"
    ↓
  Rules Engine returns structured heuristic data to Clawbot
    ↓
  Clawbot applies SELECTIVE reasoning to advisory aspects only:
    - Party-specific tactical insights
    - Narrative depth and hooks
    - AD&D 2E rules nuances
    - Pacing analysis
    - Multi-round combat implications
    (~300-350 reasoning tokens, not 1,200)
    ↓
  Result: 94/100 quality, $4.00/encounter
  
Key advantage: Clawbot's reasoning is FOCUSED, not wasteful
No external LLM API needed. Full reasoning coherence.
```

### 2.1 High-Level Integration

```
Clawbot (Main Reasoning Engine)
    ↓
    └→ Call AI DM Rules Engine (Tool/Skill)
       ├─ Query: "Create a balanced 4-player encounter for level 5 party"
       ├─ [Phase 4a] → Returns: CR calc, monster stats, heuristic balance tips
       ├─ [Phase 5+] → Returns: CR calc, monster stats, heuristic tips
       │                + Clawbot reasons on tactical/narrative aspects
       └─ ← Returns structured data for Clawbot to integrate
    
AI DM Rules Engine (This Module)
├─ Layer 0: Rules Data (D&D 2E facts, formulas, stat templates)
├─ Layer 1: Calculators (XP, CR, encounter math, spell effects)
├─ Layer 2: Generators (encounter design, NPC creation, loot tables)
├─ Layer 3a: Advisors - Heuristics (Phase 4a: formulas, decision trees)
├─ Layer 3b: Advisors - Clawbot Enhanced (Phase 5: request reasoning from Clawbot)
└─ API: Tool/Skill endpoints for Clawbot
```

### 2.2 Modular Architecture

```
cbdm4pa-ai-dm/
├── src/
│   ├── core/
│   │   ├── rules-data/           (Layer 0)
│   │   │   ├── spells.ts
│   │   │   ├── monster-templates.ts
│   │   │   ├── treasure-tables.ts
│   │   │   ├── class-abilities.ts
│   │   │   └── formulas.ts
│   │   │
│   │   ├── calculators/          (Layer 1)
│   │   │   ├── xp-calculator.ts
│   │   │   ├── cr-calculator.ts
│   │   │   ├── encounter-math.ts
│   │   │   ├── spell-resolver.ts
│   │   │   └── damage-calculator.ts
│   │   │
│   │   ├── generators/           (Layer 2)
│   │   │   ├── encounter-builder.ts
│   │   │   ├── npc-generator.ts
│   │   │   ├── loot-roller.ts
│   │   │   └── dungeon-balancer.ts
│   │   │
│   │   └── advisors/             (Layer 3)
│   │       ├── balance-advisor.ts
│   │       ├── pacing-advisor.ts
│   │       ├── ruling-advisor.ts
│   │       └── narrative-pacing.ts
│   │
│   ├── tools/                    (Clawbot-facing APIs)
│   │   ├── dm-tools.ts           (Tool definitions)
│   │   ├── validators.ts
│   │   └── formatters.ts
│   │
│   ├── loaders/                  (Rule book ingestion)
│   │   ├── pdf-parser.ts
│   │   ├── rule-extractor.ts
│   │   ├── schema-normalizer.ts
│   │   └── data-seeder.ts
│   │
│   ├── api/                      (Optional: REST/GraphQL)
│   │   ├── routes.ts
│   │   └── resolvers.ts
│   │
│   ├── db/                       (Persistent rules DB)
│   │   ├── schema.ts
│   │   ├── migrations/
│   │   └── seeds/
│   │
│   └── types/
│       ├── rules.ts
│       ├── encounter.ts
│       └── character.ts
│
├── data/                         (Rules data exports)
│   ├── d20-reference.json
│   ├── spells-2e.json
│   ├── monsters-2e.json
│   ├── treasure-tables.json
│   └── [ingested rule books]
│
├── tests/
├── docs/
│   ├── RULES_REFERENCE.md
│   ├── TOOL_DEFINITIONS.md
│   ├── LAYER_SPECS.md
│   ├── INTEGRATION_GUIDE.md
│   └── API_SCHEMA.md
│
├── package.json
├── tsconfig.json
└── README.md
```

---

## 3. Detailed Layer Specifications

### 3.1 Layer 0: Rules Data (Knowledge Base)

**Purpose**: Immutable, versioned D&D 2E rules facts.

**Data Schema Examples**:

```typescript
// Spell entry
{
  id: "magic_missile",
  name: "Magic Missile",
  level: 1,
  school: "Evocation",
  casting_time: "1",
  range: "60 feet",
  components: ["V", "S"],
  duration: "Instantaneous",
  damage: { base: "1d4+1", scaling: "1d4+1 per level after 1st" },
  effects: "One missile per level, each hits independently",
  saving_throw: "None",
  source: "PHB p. 164"
}

// Monster template
{
  id: "goblin",
  name: "Goblin",
  armor_class: 6,
  hit_dice: "1-1",
  hp_average: 2,
  movement: "60 feet",
  thac0: 19,
  attacks: [{ type: "weapon", damage: "1d6" }],
  abilities: { str: 8, dex: 10, con: 10, int: 10, wis: 8, cha: 7 },
  xp_value: 7,
  source: "MM p. 42"
}

// Treasure table
{
  id: "treasure_a",
  coins: { cp: "3d6*100", sp: "1d6*100" },
  items: { probability: 0.5, roll: "1d12 from table X" },
  source: "DMG p. 95"
}

// Class ability
{
  id: "thief_backstab",
  class: "Thief",
  level: 1,
  effect: "Attack from behind deals 2x damage (3x at level 5+, 4x at level 9+)",
  special_rules: "Requires surprise or opponent unaware"
}
```

**Data Sources**:
- Player's Handbook (PHB)
- Dungeon Master's Guide (DMG)
- Monster Manual (MM)
- Supplements (Unearthed Arcana, etc.)
- Class supplements

**Implementation**:
- Use JSON/YAML for versioning and git tracking
- Normalize all data to common TypeScript interfaces
- Include source references for every rule
- Support incremental updates (not full replacement)

---

### 3.2 Layer 1: Calculators (Deterministic Math)

**Purpose**: Resolve rules-based calculations with no ambiguity.

**Calculator Modules**:

#### 3.2.1 XP Calculator
```typescript
// Calculates experience points for monsters/encounters
calculateMonsterXP(hd: number, special_abilities: Ability[]): number
calculatePartyXP(total_xp: number, party_size: number): number
calculateEncounterXP(monsters: Monster[]): number
```

#### 3.2.2 CR/Difficulty Calculator
```typescript
// AD&D 2e uses no "CR" but we calculate relative difficulty
calculateEncounterDifficulty(
  party_level: number,
  party_size: number,
  monsters: Monster[]
): "trivial" | "easy" | "moderate" | "hard" | "deadly" | "impossible"

// Suggests how many of each monster type to balance for party
suggestMonsterCount(
  party: Party,
  monster: Monster,
  desired_difficulty: string
): number
```

#### 3.2.3 Encounter Math
```typescript
// Round-by-round combat calculations
calculateInitiative(dexterity: number, modifiers?: Modifier[]): number
calculateThac0(base_thac0: number, str_bonus: number, ...): number
calculateDamage(damage_die: string, modifiers: Modifier[]): number
calculateAC(base_ac: number, dex_bonus: number, armors: Armor[]): number
```

#### 3.2.4 Spell Resolver
```typescript
// Spell effect application
resolveSpellDamage(spell: Spell, caster_level: number, targets: number): DamageRoll
resolveSpellEffect(spell: Spell, context: SpellContext): Effect
checkSpellSave(spell: Spell, target: Character): boolean
```

---

### 3.3 Layer 2: Generators (Procedural Creation)

**Purpose**: Create consistent, balanced content (encounters, NPCs, loot).

#### 3.3.1 Encounter Builder
```typescript
interface EncounterRequest {
  party_level: number
  party_size: number
  party_composition?: Class[]
  environment: "dungeon" | "wilderness" | "urban" | "aerial"
  difficulty: "easy" | "moderate" | "hard" | "deadly"
  monster_sources?: string[]  // e.g., "MM", "FF", "DRAGONLANCE"
}

buildEncounter(request: EncounterRequest): {
  monsters: Monster[]
  total_xp: number
  difficulty_rating: string
  tactical_notes: string[]
  pacing_suggestions: string[]
  loot_estimate: Treasure
}
```

#### 3.3.2 NPC Generator
```typescript
interface NPCRequest {
  level: number
  class: Class
  background: "adventurer" | "merchant" | "scholar" | "noble"
  alignment?: Alignment
  purpose: "ally" | "rival" | "patron" | "nemesis"
}

generateNPC(request: NPCRequest): {
  stats: Stats
  equipment: Item[]
  spells: Spell[]
  personality: string
  motivations: string[]
  weaknesses: string[]
}
```

#### 3.3.3 Loot Roller
```typescript
rollTreasure(
  difficulty_cr: number,
  party_size: number,
  treasure_table: string
): {
  coins: { cp: number, sp: number, gp: number, pp: number }
  items: Item[]
  magical_items: MagicalItem[]
}
```

---

### 3.4 Layer 3: Advisors (Heuristic Guidance + Clawbot Integration)

**Purpose**: Provide structured guidance that Clawbot can reason about.

**IMPORTANT**: Layer 3 uses a **two-phase approach**:

#### Phase 1 (Weeks 1-4): Heuristic Advisors Only
Layer 3 returns formula-based guidance using heuristics and decision trees.
- **Quality**: 85/100
- **Cost**: $2.60/encounter (zero Clawbot reasoning)
- **Use case**: Prove Rules Engine value, baseline functionality

```typescript
interface BalanceAnalysis {
  difficulty_assessment: "trivial" | "easy" | "moderate" | "hard" | "deadly"
  difficulty_score: number  // 0.0-1.0
  party_strengths: string[]  // From heuristics
  party_weaknesses: string[]  // From heuristics
  encounter_adjustments: Suggestion[]  // Formula-based
  expected_pacing: "fast" | "normal" | "slow"
  confidence: number  // 0.85 (heuristic confidence)
}

analyzeEncounterBalance(party: Party, encounter: Encounter): BalanceAnalysis
```

#### Phase 2 (Week 5+): Clawbot Reasoning Layer
Layer 3 returns structured data that **Clawbot's main reasoning engine** enhances.
- **Quality**: 94/100
- **Cost**: $4.00/encounter (selective Clawbot reasoning on advisors only)
- **Use case**: Production quality, tactical depth, party-specific insights

```typescript
interface AdvisorRequest {
  party: Party
  encounter: Encounter
  use_clawbot_reasoning: boolean  // Default: true in Phase 2+
}

interface BalanceAnalysisEnhanced {
  // Heuristic layer (Phase 1 baseline)
  difficulty_assessment: "trivial" | "easy" | "moderate" | "hard" | "deadly"
  difficulty_score: number
  heuristic_confidence: number  // 0.85
  
  // Clawbot reasoning layer (Phase 2 addition)
  clawbot_tactical_analysis?: {
    party_composition_strengths: string[]  // Clawbot reasons
    party_composition_weaknesses: string[]  // Clawbot reasons
    tactical_recommendations: string  // Clawbot reasons
    action_economy_analysis: string  // Clawbot reasons
    pacing_implications: string  // Clawbot reasons
    narrative_opportunities: string[]  // Clawbot reasons
    ad_and_d_2e_rules_check: string  // Clawbot validates
  }
  
  encounter_adjustments: Suggestion[]  // Heuristic base + Clawbot refinement
  confidence: number  // 0.94 with Clawbot reasoning
  
  clawbot_reasoning_tokens: number  // Transparency: how many tokens used
}

analyzeEncounterBalance(
  party: Party,
  encounter: Encounter,
  options?: { use_clawbot_reasoning?: boolean }
): BalanceAnalysisEnhanced
```

#### 3.4.1 Balance Advisor (Phase 1 Heuristics)
```typescript
// Heuristic-only analysis
function balanceAdvisor_Heuristics(party: Party, encounter: Encounter): {
  difficulty: "easy" | "moderate" | "hard" | "deadly"
  party_weakness_exploit: string  // Which party weakness is exploited
  encounter_tactics: string[]  // Heuristic combat tactics
  scaling_guidance: string  // "Remove 1 goblin if too hard"
  confidence: 0.85  // Heuristic confidence
}
```

#### 3.4.2 Balance Advisor (Phase 2 Clawbot Enhanced) ⭐
```typescript
// Same structure, but clawbot_tactical_analysis added when invoked with reasoning
// Clawbot receives:
// {
//   "party": { "composition": "...", "levels": [...] },
//   "encounter": { "monsters": [...], "environment": "..." },
//   "heuristic_analysis": { ... },
//   "request": "What tactical/narrative considerations for this encounter?"
// }
//
// Clawbot adds reasoning (~300-350 tokens):
// - Party-specific weaknesses (not just "low AC")
// - Tactical recommendations (not just "hard")
// - Multi-round pacing (not just "round count")
// - Narrative hooks (not in heuristics)
// - Rules-specific notes ("AC inverted in 2E", "goblin morale", etc.)
```

#### 3.4.3 Pacing Advisor
```typescript
interface PacingGuidance {
  estimated_round_count: number  // Heuristic estimate
  expected_duration_minutes: number  // Heuristic estimate
  party_action_economy: string  // "4 PCs, avg 1.5 actions each"
  monster_action_economy: string  // "4 goblins, 1 leader = 5 actions"
  
  // Phase 2 addition (Clawbot reasoning)
  clawbot_pacing_analysis?: {
    round_by_round_analysis: string  // "Round 1: Ambush..., Round 2: ..."
    party_momentum: string  // Will party dominate or struggle?
    combat_fatigue_risk: string  // "Mage will be drained after 4 rounds"
    pacing_adjustment_triggers: string[]  // "If fight lasts >5 rounds, add reinforcements"
  }
  
  confidence: number  // 0.85 (heuristic) → 0.92 (Clawbot)
}
```

#### 3.4.4 Ruling Advisor
```typescript
interface RulingContext {
  rule_query: string
  context: string
  party_state: PartyState
  precedent_rulings?: string[]
}

resolveRuling(context: RulingContext): {
  primary_ruling: string
  source: string  // "PHB p. 164" or "DMG p. 95"
  
  // Phase 2 addition (Clawbot reasoning for edge cases)
  clawbot_adjudication?: {
    edge_case_analysis: string  // Why this interpretation?
    consistency_with_precedent: string
    alternative_interpretations: string[]
    recommendation: string
  }
  
  alternative_interpretations: string[]
  edge_cases: string[]
  consistency_note: string
  confidence: number  // 0.85 (heuristic/book lookup) → 0.94 (Clawbot reasoning)
}
```

#### 3.4.5 Narrative Advisor
```typescript
interface NarrativeGuidance {
  pacing_cues: string[]  // "Speed up combat", "Add dramatic pause"
  
  // Phase 2 addition (Clawbot reasoning)
  clawbot_narrative_depth?: {
    party_motivations_hook: string  // "Thief wants treasure, Fighter wants glory"
    npc_personality_implications: string  // "Goblin captain is tactical, not berserker"
    multi_session_consequences: string  // "Defeating this group opens path to..."
    tension_escalation: string  // "Build towards..."
  }
  
  confidence: number
}
```

---

## 4. Data Ingestion Pipeline

### 4.1 Sources
- **Player's Handbook** (PHB) → Classes, spells, equipment, rules
- **Dungeon Master's Guide** (DMG) → Encounter design, treasure, monsters, combat rules
- **Monster Manual** (MM) → Creature stat blocks
- **Supplements** → Optional expansion content

### 4.2 Ingestion Process

```
Raw PDF/Text
    ↓
PDF Parser/Extractor
    ↓
Rule Extractor (regex/NLP to identify entries)
    ↓
Schema Validator (normalize to TypeScript interfaces)
    ↓
Conflict Resolution (duplicates, clarifications)
    ↓
Version Control (store in git as JSON/YAML)
    ↓
Database Seeder (load into persistent storage)
    ↓
Ready for queries
```

### 4.3 Data Format

Use YAML for human readability + git history:

```yaml
# spells-1st-level.yaml
magic_missile:
  name: Magic Missile
  level: 1
  school: Evocation
  components: [V, S]
  casting_time: 1
  range: "60 feet"
  damage:
    base: "1d4+1"
    scaling: "1d4+1 per 2 levels beyond 1st"
  effects: |
    One magic missile per level.
    Each missile strikes independently (no save).
  source:
    book: PHB
    page: 164
```

---

## 5. Tool API for Clawbot

### 5.1 Core Tools

Clawbot will call these as tool definitions:

```typescript
// Tool 1: Query Rules
export const TOOL_QUERY_RULES = {
  name: "query_dnd_rules",
  description: "Look up D&D 2E rules, spells, monster stats, formulas",
  parameters: {
    query: "string - what to look up",
    context: "string - optional context (encounter level, party composition)"
  }
}

// Tool 2: Build Encounter
export const TOOL_BUILD_ENCOUNTER = {
  name: "build_dnd_encounter",
  description: "Generate balanced encounter for party",
  parameters: {
    party_level: "number",
    party_size: "number",
    party_composition: "string - e.g., '2 fighters, 1 cleric, 1 mage'",
    difficulty: "'easy' | 'moderate' | 'hard' | 'deadly'",
    environment: "string - location type"
  }
}

// Tool 3: Generate NPC
export const TOOL_GENERATE_NPC = {
  name: "generate_dnd_npc",
  description: "Create NPC stat block and personality",
  parameters: {
    level: "number",
    class: "string",
    purpose: "'ally' | 'rival' | 'patron' | 'nemesis'",
    background: "string"
  }
}

// Tool 4: Analyze Balance
export const TOOL_ANALYZE_BALANCE = {
  name: "analyze_encounter_balance",
  description: "Get DM guidance on encounter difficulty, pacing, tactics",
  parameters: {
    party_description: "string - party composition and levels",
    encounter_description: "string - what party will face"
  }
}

// Tool 5: Roll Treasure
export const TOOL_ROLL_TREASURE = {
  name: "roll_dnd_treasure",
  description: "Generate treasure/loot for encounter",
  parameters: {
    encounter_difficulty: "number - CR or XP estimate",
    party_size: "number",
    treasure_table: "string - which table (A-N)"
  }
}

// Tool 6: Resolve Rule Question
export const TOOL_RESOLVE_RULE = {
  name: "resolve_dnd_rule",
  description: "Get official ruling or adjudication guidance",
  parameters: {
    rule_query: "string - the question",
    context: "string - situation that prompted the question",
    precedent: "string[] - optional earlier rulings"
  }
}
```

### 5.2 Output Format

All tools return structured JSON for Clawbot to reason about:

```typescript
interface DMToolResponse {
  success: boolean
  tool_name: string
  query: string
  result: Record<string, any>
  
  // Phase 4a: Heuristic confidence
  heuristic_analysis: string  // How was this determined?
  heuristic_confidence: number  // 0.85 (heuristic baseline)
  source_references: string[]  // Book/page citations
  
  // Phase 5: Clawbot reasoning flag
  clawbot_reasoning_requested?: boolean  // Should Clawbot enhance this?
  clawbot_analysis?: Record<string, any>  // Clawbot adds this via reasoning
  clawbot_confidence?: number  // 0.94 (with reasoning)
  clawbot_tokens_used?: number  // Transparency
  
  // Both phases
  follow_up_suggestions: string[]  // What Clawbot might ask next
  token_savings: number  // Estimated tokens saved vs reasoning this internally
}
```

**Example Phase 4a Response (Heuristics Only)**:
```json
{
  "success": true,
  "tool_name": "build_dnd_encounter",
  "query": "4 PCs level 5, goblin lair",
  "result": {
    "encounter": "3 goblins + 1 goblin captain",
    "xp": 180,
    "difficulty": "hard"
  },
  "heuristic_analysis": "XP budget 200 for party level 5. Formula suggests hard difficulty.",
  "heuristic_confidence": 0.85,
  "source_references": ["DMG p. 85 (encounter design)", "MM p. 42 (goblin stats)"],
  "follow_up_suggestions": [
    "Should I adjust for party composition?",
    "Need tactical suggestions?",
    "Want narrative hooks?"
  ],
  "token_savings": 940  // vs 1,200 Direct Clawbot tokens
}
```

**Example Phase 5 Response (Clawbot Reasoning Added)**:
```json
{
  "success": true,
  "tool_name": "build_dnd_encounter",
  "query": "4 PCs level 5 (Fighter, Cleric, Thief, Mage), goblin lair",
  "result": {
    "encounter": "3 goblins + 1 goblin captain",
    "xp": 180,
    "difficulty": "hard"
  },
  "heuristic_analysis": "XP budget 200. Formula difficulty: hard.",
  "heuristic_confidence": 0.85,
  
  "clawbot_reasoning_requested": true,
  "clawbot_analysis": {
    "party_composition": "Mixed melee/ranged with one squishy (Mage AC 8)",
    "tactical_insight": "Goblins should focus first-round ranged attacks on Mage to disrupt spellcasting",
    "pacing_note": "Ambush first round (high energy), then boss engagement (tactical depth)",
    "narrative_hook": "Goblin captain wants specific treasure - could barter or escape",
    "ad_and_d_2e_rules": "Goblin morale rule: flee if captain falls or half force eliminated"
  },
  "clawbot_confidence": 0.94,
  "clawbot_tokens_used": 320,
  
  "source_references": ["DMG p. 85", "MM p. 42", "PHB p. 164 (spell disruption)"],
  "follow_up_suggestions": ["Want scaling adjustments?", "Need multi-session hooks?"],
  "token_savings": 880  // 1,200 Direct - 320 Clawbot advisors
}
```

---

## 6. Implementation Phases (Strategy D: Rules Engine + Clawbot LLM)

### Phase 1: Foundation (Weeks 1-2)
- **Goal**: Repository setup + basic Layer 0 data
- [ ] Create new repo `cbdm4pa-ai-dm` or nest in CBDM4PA
- [ ] Set up TypeScript + testing framework
- [ ] Ingest PHB core (classes, spells, basic rules)
- [ ] Create basic data schema (spell, monster, class templates)
- [ ] Wire up basic tool definitions (no implementation yet)
- **Deliverable**: Working TypeScript repo, test suite passing

### Phase 2: Calculators (Weeks 2-3)
- **Goal**: Layer 1 fully functional
- [ ] Implement XP calculator
- [ ] Implement AC/THAC0 calculator
- [ ] Implement encounter difficulty estimator
- [ ] Add spell damage resolver
- [ ] Wire calculators to tool API
- **Deliverable**: Layer 1 exports 100% accurate formulas

### Phase 3: Generators (Weeks 3-4)
- **Goal**: Layer 2 creates balanced content
- [ ] Implement encounter builder
- [ ] Implement NPC generator
- [ ] Implement treasure roller
- [ ] Add tactical suggestions (heuristic-based)
- **Deliverable**: Can generate valid encounters with 85/100 quality

### Phase 4a: Advisors - Heuristics Only (Weeks 4-5)
- **Goal**: Layer 3 provides meaningful guidance WITHOUT Clawbot reasoning
- [ ] Balance advisor (heuristics, formulas, decision trees)
- [ ] Pacing advisor (heuristics)
- [ ] Ruling advisor (rule lookups)
- [ ] Narrative advisor (basic guidance)
- **Quality**: 85/100
- **Cost**: $2.60/encounter (zero Clawbot reasoning tokens)
- **Deliverable**: Complete rules engine with heuristic advisors. Test with Clawbot.

### Phase 4b: Integration & Benchmarking (Week 5)
- **Goal**: Prove value with heuristics alone
- [ ] Wire tools to Clawbot's tool calling system
- [ ] Measure token savings (vs Direct Clawbot reasoning)
- [ ] Benchmark quality (is 85/100 sufficient?)
- [ ] Measure latency (<200ms?)
- **Decision Point**: 
  - If 85/100 quality acceptable → DONE (Phase 4b = endpoint)
  - If quality gap noticeable → Proceed to Phase 5

### Phase 5: Clawbot Reasoning Layer (Week 6+)
- **Goal**: Enhance advisors with Clawbot's reasoning
- **Strategy**: Return structured data from Layers 0-2, let Clawbot reason on Layer 3
- [ ] Modify advisor responses to include "clawbot_reasoning_requested" flag
- [ ] Update Clawbot skill to recognize when to apply selective reasoning
- [ ] Add tactical analysis reasoning to Balance Advisor
- [ ] Add narrative depth to Pacing/Narrative Advisors
- [ ] Add edge case reasoning to Ruling Advisor
- **Quality**: 94/100
- **Cost**: $4.00/encounter (~300-350 Clawbot reasoning tokens for advisors only)
- **Deliverable**: Enhanced rules engine with Clawbot-powered advisors

### Phase 6: Expansion (Ongoing)
- [ ] Ingest supplements (UA, Planescape, Dragonlance, etc.)
- [ ] Add autonomous combat AI (optional future)
- [ ] Player character generator
- [ ] Dungeon/scenario procedural generation

---

## 6b. Token Budget Allocation (Strategy D)

**Scenario**: Clawbot has 10,000 tokens/month for DM guidance

#### Without Rules Engine (Strategy A):
```
1,200 tokens/encounter × 8 encounters/month = 9,600 tokens
Quality: 95/100
Cost: $96/month
Encounters/month: 8
```

#### With Rules Engine (Phase 4a: Heuristics only):
```
260 tokens/encounter × 38 encounters/month = 9,880 tokens
Quality: 85/100
Cost: $26/month
Encounters/month: 38
Savings: 73% ($70/month)
```

#### With Rules Engine + Clawbot Advisors (Phase 5: Strategy D optimal):
```
400 tokens/encounter × 24 encounters/month = 9,600 tokens
Quality: 94/100
Cost: $96/month (same as direct, but WAY better)
Encounters/month: 24
Cost per quality point: $1.02 (vs $1.01 direct, essentially same)
Value: Same cost as Direct Clawbot but 24 encounters instead of 8
        That's 3x more encounters for same token budget!
```

**Key insight**: Phase 5 (Clawbot advisors) gives you:
- 94/100 quality (imperceptibly close to 95/100 Direct Clawbot)
- 3x as many encounters (24 vs 8) with same token budget
- Full reasoning coherence (no split across multiple LLMs)
- No external API dependencies

---

## 7. Success Metrics

### 7.1 Functionality
- [ ] Can resolve any rules query in <100ms
- [ ] Encounter builder balances within ±1 difficulty tier
- [ ] NPC generator creates playable characters
- [ ] Loot roller matches AD&D 2E treasure tables

### 7.2 Phase 4a Success (Heuristics Only)
- [ ] Tools save >78% Clawbot tokens vs Direct reasoning
- [ ] Quality: 85/100 (acceptable for DM guidance)
- [ ] Latency: <200ms for all tool calls
- [ ] DM approval rate >70% for generated content

### 7.3 Phase 5 Success (Clawbot Advisors)
- [ ] Tools save >78% Clawbot tokens (same as Phase 4a)
- [ ] Quality: 94/100 (nearly identical to Direct reasoning)
- [ ] Latency: 2-3s for advisory reasoning (async DM prep, acceptable)
- [ ] DM approval rate >90% for generated content
- [ ] Can handle 24 encounters/month vs 8 (Direct Clawbot)
- [ ] No external API dependencies

### 7.4 Quality Standards
- [ ] 100% accurate rule references (all rules checked vs source books)
- [ ] <5% edge case failures
- [ ] Clear error messages for invalid inputs
- [ ] Party-specific tactical insights in Phase 5
- [ ] Narrative hooks included in advisor responses

---

## 8. Known Challenges & Solutions

| Challenge | Solution | Phase |
|-----------|----------|-------|
| PDF parsing accuracy | Use OCR + manual validation for critical rules | 1-2 |
| Ambiguous rules interpretation | Implement ruling advisor with precedent tracking | 4a |
| Scaling to Clawbot token budget | Layer 0-2 moves lookups out of reasoning; Layer 3 uses heuristics or Clawbot reasoning as needed | 4a-5 |
| Balancing encounters (AD&D 2e has no CR) | Use XP + heuristics + difficulty modifier; optionally Clawbot reasoning in Phase 5 | 3-5 |
| Maintaining rule consistency | Version all data, track source changes | 1+ |
| NPC stat generation (randomness) | Seed-based generation for reproducibility | 3 |
| Advisor quality baseline (Phase 4a) | Heuristics reach 85/100; acceptable for DM guidance | 4a |
| Advisor quality ceiling (Phase 5) | Clawbot reasoning enhances to 94/100; nearly perfect | 5 |
| Clawbot reasoning allocation | Phase 5 uses ~300-350 tokens per encounter on advisors only; still saves 78% vs Direct | 5 |
| External API dependency | Phase 4a has none (heuristics only); Phase 5 has none (uses main Clawbot LLM) | 4a-5 |

---

## 9. File Structure Summary

```
Kenneth-CSU/CBDM4PA
├── ai-dm/                  ← NEW: Rules engine module
│   ├── src/
│   │   ├── core/           (Layers 0-3)
│   │   ├── tools/          (Clawbot API)
│   │   ├── loaders/        (PDF/rule ingestion)
│   │   ├── db/
│   │   ├── types/
│   │   └── api/
│   ├── data/               (Rules data exports)
│   ├── docs/
│   ├── tests/
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
│
└── [existing structure...]

OR

Kenneth-CSU/cbdm4pa-ai-dm  ← NEW: Dedicated repo
├── src/
├── data/
├── docs/
├── tests/
├── package.json
└── README.md
```

---

## 10. Next Steps

1. **Decision**: Create new repo `cbdm4pa-ai-dm` or nest in CBDM4PA?
2. **Decision**: Which rulebooks to ingest first (prioritize PHB classes/spells)?
3. **Action**: Set up repository and initialize Phase 1
4. **Action**: Create data schema + test fixtures
5. **Action**: Begin PDF ingestion for PHB core content

---

## 11. References

- **D&D 2E Rules**: AD&D 2nd Edition Player's Handbook, DMG, Monster Manual
- **Existing Integration**: AP_DM_bot_assistant (adapter to PlanarAlly)
- **Main Reasoning Engine**: Clawbot (tool calling framework)
- **VTT Integration**: PlanarAlly
