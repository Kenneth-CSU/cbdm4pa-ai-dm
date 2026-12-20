# Initial TypeScript Type Definitions

This document provides the base interfaces and types for the AI DM Rules Engine. These should be implemented in `src/types/` directory.

---

## 1. Common Types (`src/types/common.ts`)

```typescript
// Enumerations
export enum Alignment {
  LawfulGood = "LG",
  NeutralGood = "NG",
  ChaoticGood = "CG",
  LawfulNeutral = "LN",
  TrueNeutral = "N",
  ChaoticNeutral = "CN",
  LawfulEvil = "LE",
  NeutralEvil = "NE",
  ChaoticEvil = "CE"
}

export enum PlayerClass {
  Barbarian = "barbarian",
  Bard = "bard",
  Cleric = "cleric",
  Druid = "druid",
  Fighter = "fighter",
  Mage = "mage",
  Paladin = "paladin",
  Ranger = "ranger",
  Rogue = "rogue", // Thief
  Sorcerer = "sorcerer",
  Warlock = "warlock",
  Monk = "monk"
}

export enum MonsterType {
  Beast = "beast",
  Humanoid = "humanoid",
  Undead = "undead",
  Construct = "construct",
  Elemental = "elemental",
  Giant = "giant",
  Aberration = "aberration",
  Dragon = "dragon",
  Plant = "plant",
  Monstrous = "monstrous"
}

export enum Difficulty {
  Trivial = "trivial",
  Easy = "easy",
  Moderate = "moderate",
  Hard = "hard",
  Deadly = "deadly",
  Impossible = "impossible"
}

export enum School {
  Abjuration = "abjuration",
  Conjuration = "conjuration",
  Divination = "divination",
  Enchantment = "enchantment",
  Evocation = "evocation",
  Illusion = "illusion",
  Necromancy = "necromancy",
  Transmutation = "transmutation"
}

// Fundamental types
export interface Stats {
  str: number  // Strength
  dex: number  // Dexterity
  con: number  // Constitution
  int: number  // Intelligence
  wis: number  // Wisdom
  cha: number  // Charisma
}

export interface StatModifier {
  stat: keyof Stats
  modifier: number
  source: string
}

export interface DamageRoll {
  dice: string        // "1d6", "2d8+2", etc.
  base: number
  modifier: number
  total: number
  rolled: number[]
}

export interface SaveThrow {
  type: "poison" | "death" | "magic" | "wand" | "petrify" | "breath"
  targetValue: number
  characterLevel: number
  modifiers: number[]
  succeeded: boolean
}

export interface SourceReference {
  book: "PHB" | "DMG" | "MM" | "UA" | "FF" | "DRAGONLANCE" | "PLANESCAPE" | "FORGOTTEN_REALMS" | "OTHER"
  page: number
  edition: "2e" | "2.5e"
  url?: string
}

export interface Modifier {
  value: number
  source: string
  type: "ability" | "magical" | "circumstance" | "penalty"
}

export interface Effect {
  id: string
  name: string
  description: string
  duration: string
  saving_throw?: string
  concentration?: boolean
}
```

---

## 2. Rules Types (`src/types/rules.ts`)

```typescript
import { Stats, StatModifier, SourceReference, School, MonsterType, Alignment } from "./common"

// SPELL
export interface Spell {
  id: string
  name: string
  level: 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
  school: School
  components: ("V" | "S" | "M")[]  // Verbal, Somatic, Material
  material_component?: string
  casting_time: string              // "1 action", "1 round", etc.
  range: string                     // "60 feet", "Self", "Touch", etc.
  duration: string
  damage?: {
    base: string                    // "1d6", "2d8", etc.
    scaling?: string                // "1d6 per 2 levels"
  }
  saving_throw?: string
  concentration?: boolean
  ritual?: boolean
  description: string
  effects: string[]
  source: SourceReference
}

export interface SpellEffect {
  spell_id: string
  caster_level: number
  targets: number
  damage: string
  damage_roll?: number
  area?: string
  duration?: string
}

// MONSTER/CREATURE
export interface MonsterStats {
  hit_dice: string               // "1-1", "2+2", "3-2", etc.
  hp_roll?: string
  hp_average: number
  hit_points?: number            // Current HP
}

export interface MonsterAttack {
  name: string
  type: "weapon" | "spell" | "ability" | "breath" | "gaze"
  damage: string                 // "1d6", "2d8+2", etc.
  additional_effect?: string
  special?: string
}

export interface Monster {
  id: string
  name: string
  armor_class: number            // AD&D: lower is better (10 = no armor)
  movement: string               // "60 feet", "30 ft./swim 60 ft."
  monster_type: MonsterType
  hit_dice: string
  hp_average: number
  hp_current?: number
  thac0: number                  // To Hit Armor Class 0
  attacks: MonsterAttack[]
  special_abilities?: string[]
  abilities: Stats
  abilities_modifiers?: StatModifier[]
  saving_throw_base: number
  xp_value: number
  treasure?: string              // e.g., "Type A"
  environment: string[]
  organization: string
  intelligence: "Animal" | "Low" | "Average" | "High" | "Very High" | "Genius"
  alignment?: Alignment
  skills?: Record<string, number>
  challenge_rating?: number      // Calculated for reference
  source: SourceReference
  notes?: string
}

export interface MonsterTemplate {
  base_monster: Monster
  variant_name: string
  modifications: Partial<Monster>
}

// TREASURE
export interface TreasureCoins {
  cp?: number  // Copper
  sp?: number  // Silver
  gp?: number  // Gold
  pp?: number  // Platinum
}

export interface TreasureItem {
  id: string
  name: string
  quantity: number
  value_gp: number
}

export interface MagicalItem {
  id: string
  name: string
  type: string
  rarity: "Common" | "Uncommon" | "Rare" | "Very Rare" | "Legendary"
  value_gp?: number
  description: string
  properties: string[]
  source: SourceReference
}

export interface Treasure {
  coins: TreasureCoins
  items: TreasureItem[]
  magical_items: MagicalItem[]
  total_value_gp: number
}

export interface TreasureTable {
  id: string
  name: string
  coin_rolls: {
    copper?: string
    silver?: string
    gold?: string
    platinum?: string
  }
  items: {
    probability: number
    rolls?: string
  }
  magical_items?: {
    probability: number
    count: string
  }
  source: SourceReference
}

// CLASS ABILITIES
export interface ClassAbility {
  id: string
  name: string
  class: PlayerClass
  level: number
  description: string
  prerequisites?: string
  limitations?: string
  source: SourceReference
}

export interface Equipment {
  id: string
  name: string
  type: "weapon" | "armor" | "shield" | "adventuring_gear" | "tool"
  weight_lb?: number
  cost_gp?: number
  armor_class?: number
  damage?: string
  properties: string[]
  source: SourceReference
}

// FORMULAS
export interface Formula {
  id: string
  name: string
  formula: string              // e.g., "10 + DEX modifier"
  variables?: Record<string, string>
  example?: string
  source: SourceReference
}

import { PlayerClass } from "./common"
```

---

## 3. Encounter Types (`src/types/encounter.ts`)

```typescript
import { Monster, Treasure, Equipment } from "./rules"
import { Character, NPC } from "./character"
import { Difficulty, Alignment } from "./common"

export interface EncounterRequest {
  party_level: number
  party_size: number
  party_composition?: Array<{
    class: string
    level: number
    count?: number
  }>
  party_description?: string
  environment: "dungeon" | "wilderness" | "urban" | "aerial" | "water" | "other"
  difficulty: Difficulty | string
  monster_sources?: string[]  // Allowed monster books
  constraints?: {
    no_undead?: boolean
    no_flying?: boolean
    max_monsters?: number
    min_xp?: number
    max_xp?: number
  }
  seed?: number  // For reproducibility
}

export interface EncounterMonster extends Monster {
  hp_current: number
  initiative?: number
  round_actions: number
}

export interface TacticalPosition {
  monster_id: string
  x: number
  y: number
  facing: "north" | "south" | "east" | "west"
}

export interface TacticalSuggestion {
  round: number
  actor: string
  action: string
  reasoning: string
  alternative?: string
}

export interface Encounter {
  id: string
  name: string
  difficulty: Difficulty
  monsters: EncounterMonster[]
  total_xp: number
  party_xp_per_member?: number
  estimated_duration_rounds: number
  estimated_duration_minutes: number
  treasure: Treasure
  environment_notes: string
  tactical_suggestions: TacticalSuggestion[]
  pacing_notes: string[]
  environmental_hazards?: string[]
  special_conditions?: string[]
  created_at: Date
  source?: {
    created_by: "ai" | "user"
    seed?: number
  }
}

export interface EncounterAnalysis {
  difficulty: Difficulty
  party_strengths: string[]
  party_weaknesses: string[]
  encounter_strengths: string[]
  encounter_weaknesses: string[]
  action_economy_analysis: string
  pacing_assessment: string
  death_risk: "low" | "medium" | "high" | "extreme"
  suggested_adjustments: EncounterAdjustment[]
  confidence: number  // 0-1
}

export interface EncounterAdjustment {
  type: "add_monster" | "remove_monster" | "modify_monster" | "add_hazard" | "modify_difficulty"
  description: string
  impact: "easy" | "moderate" | "hard" | "deadly"
  reasoning: string
}

export interface CombatRound {
  round_number: number
  initiative_order: Array<{
    actor_id: string
    actor_name: string
    initiative: number
    is_player: boolean
  }>
  actions: CombatAction[]
  status: "pending" | "in_progress" | "completed"
}

export interface CombatAction {
  actor_id: string
  action_type: "attack" | "spell" | "ability" | "move" | "dodge" | "other"
  target_id?: string
  result: "hit" | "miss" | "partial" | "failed" | "succeeded"
  damage?: number
  notes?: string
}

export interface CombatState {
  encounter_id: string
  round: number
  turn: number
  current_actor_id: string
  combatants: Array<{
    id: string
    name: string
    max_hp: number
    current_hp: number
    armor_class: number
    initiative: number
    is_player: boolean
    conditions: string[]
  }>
  history: CombatAction[]
}
```

---

## 4. Character Types (`src/types/character.ts`)

```typescript
import { Stats, StatModifier, Alignment } from "./common"
import { Spell, Equipment } from "./rules"
import { SourceReference } from "./common"
import { PlayerClass } from "./common"

export interface Character {
  id: string
  name: string
  level: number
  experience_points: number
  class: PlayerClass
  alignment: Alignment
  hit_points: number
  armor_class: number
  abilities: Stats
  abilities_modifiers: StatModifier[]
  skills: Record<string, number>
  proficiencies: string[]
  spells: Spell[]
  equipment: Equipment[]
  special_abilities: string[]
  conditions: string[]  // "frightened", "poisoned", etc.
}

export interface NPC extends Character {
  personality: string
  motivations: string[]
  fears: string[]
  connections: string[]  // Links to other NPCs
  secrets: string[]
  background: string
  quirks: string[]
}

export interface NPCRequest {
  level: number
  class: PlayerClass
  background: "adventurer" | "merchant" | "scholar" | "noble" | "criminal" | "cleric" | "other"
  purpose: "ally" | "rival" | "patron" | "nemesis" | "companion" | "antagonist"
  alignment?: Alignment
  personality_traits?: string[]
  constraints?: {
    max_equipment_value_gp?: number
    specific_spells?: Spell[]
    custom_abilities?: string[]
  }
  seed?: number
}

export interface NPCStats {
  ability_scores: Stats
  hit_points: number
  armor_class: number
  skills: Record<string, number>
  saving_throws: Record<string, number>
}

export interface CharacterSheet {
  id: string
  character: Character
  page_number?: number
  created_at: Date
  updated_at: Date
  notes: string
}

export interface Party {
  id: string
  name: string
  members: Character[]
  total_level: number
  average_level: number
  size: number
  primary_strengths: string[]
  primary_weaknesses: string[]
  group_composition_analysis: string
}
```

---

## 5. Tool Response Types (`src/types/tools.ts`)

```typescript
import { Monster, Treasure, Spell } from "./rules"
import { Encounter, EncounterAnalysis } from "./encounter"
import { NPC } from "./character"

export interface DMToolResponse<T = any> {
  success: boolean
  tool_name: string
  query: string
  result: T
  reasoning: string
  source_references: string[]
  follow_up_suggestions: string[]
  token_savings_estimate: number
  execution_time_ms: number
  warnings?: string[]
  errors?: string[]
}

export interface QueryRulesResult {
  entries: Array<{
    type: "spell" | "monster" | "ability" | "equipment" | "formula"
    data: any
    relevance_score: number
  }>
  total_matches: number
  similar_queries?: string[]
}

export interface BuildEncounterResult {
  encounter: Encounter
  difficulty_assessment: string
  recommended_adjustments: string[]
  pacing_guidance: string
  treasure_breakdown: string
}

export interface GenerateNPCResult {
  npc: NPC
  stat_array: number[]
  equipment_loadout: string[]
  spells_prepared?: string[]
  personality_summary: string
  character_motivations: string
  adventure_hooks: string[]
}

export interface AnalyzeBalanceResult {
  analysis: EncounterAnalysis
  detailed_assessment: string
  suggested_modifications: string[]
  expected_outcome: string
  confidence_level: number
}

export interface RollTreasureResult {
  treasure: Treasure
  breakdown: string
  rarity_distribution: string
  magical_items_summary?: string
}

export interface ResolveRuleResult {
  primary_ruling: string
  source: string
  alternative_interpretations: string[]
  edge_cases: string[]
  consistency_note: string
  applies_to: string[]
}

export interface ToolDefinition {
  name: string
  description: string
  parameters: Record<string, {
    type: string
    description: string
    required?: boolean
    enum?: string[]
  }>
  returns: string
}
```

---

## 6. Database Schema Types (`src/types/db.ts`)

```typescript
import { Monster, Spell, Treasure, Equipment } from "./rules"
import { NPC } from "./character"
import { SourceReference } from "./common"

export interface DBSpell extends Spell {
  id: string
  created_at: Date
  updated_at: Date
  version: number
  is_deprecated: boolean
}

export interface DBMonster extends Monster {
  id: string
  created_at: Date
  updated_at: Date
  version: number
  variant_of?: string  // If this is a variant
  official_source: SourceReference
}

export interface DBTreasureTable extends Treasure {
  id: string
  created_at: Date
  updated_at: Date
  version: number
  source: SourceReference
}

export interface DBEquipment extends Equipment {
  id: string
  created_at: Date
  updated_at: Date
  version: number
}

export interface RulingPrecedent {
  id: string
  rule_query: string
  ruling: string
  source: SourceReference
  context: string
  date_established: Date
  applies_to_campaigns?: string[]
  overrides_official?: boolean
  created_by: string
  notes: string
}

export interface AuditLog {
  id: string
  entity_type: "spell" | "monster" | "treasure" | "equipment" | "ruling"
  entity_id: string
  action: "create" | "update" | "delete"
  changes: Record<string, any>
  user: string
  timestamp: Date
}
```

---

## 7. Index File (`src/types/index.ts`)

```typescript
export * from "./common"
export * from "./rules"
export * from "./encounter"
export * from "./character"
export * from "./tools"
export * from "./db"

// Re-export commonly used types
export {
  Monster,
  Spell,
  Treasure,
  Equipment,
  Character,
  NPC,
  Encounter,
  EncounterRequest,
  Difficulty,
  Alignment,
  Stats,
  PlayerClass
}
```

---

## Usage Examples

```typescript
// Creating a spell
const magicMissile: Spell = {
  id: "magic_missile",
  name: "Magic Missile",
  level: 1,
  school: School.Evocation,
  components: ["V", "S"],
  casting_time: "1 action",
  range: "60 feet",
  duration: "Instantaneous",
  damage: {
    base: "1d4+1",
    scaling: "1d4+1 per level after 1st"
  },
  description: "Creates one or more glowing darts of magical force",
  effects: ["Each dart deals 1d4+1 damage", "Darts strike automatically"],
  source: { book: "PHB", page: 164, edition: "2e" }
}

// Creating an encounter request
const request: EncounterRequest = {
  party_level: 5,
  party_size: 4,
  party_composition: [
    { class: "Fighter", level: 5 },
    { class: "Cleric", level: 5 },
    { class: "Mage", level: 5 },
    { class: "Rogue", level: 5 }
  ],
  environment: "dungeon",
  difficulty: Difficulty.Moderate
}

// Tool response
const response: DMToolResponse<BuildEncounterResult> = {
  success: true,
  tool_name: "build_encounter",
  query: "Create a balanced encounter for 5th-level party",
  result: { /* encounter data */ },
  reasoning: "Selected 3 orc warriors and 1 orc shaman for 1,350 XP total",
  source_references: ["MM p. 76"],
  follow_up_suggestions: ["Would you like to add terrain hazards?"],
  token_savings_estimate: 450,
  execution_time_ms: 125
}
```

---

## Validation Helpers

Additional interfaces for runtime validation:

```typescript
export interface ValidationResult {
  valid: boolean
  errors: ValidationError[]
  warnings: string[]
}

export interface ValidationError {
  field: string
  message: string
  value?: any
  expected?: string
}

export type Validator<T> = (value: any) => ValidationResult
```

---

## Notes

- All types support TypeScript's strict mode
- Use `Partial<T>` for optional subsets
- Database entities include `created_at`, `updated_at`, `version` for auditing
- All D&D-specific enums are exhaustive for 2E rules
- Source references include book, page, and edition for verification
- Tool responses include token savings estimate for Clawbot optimization
