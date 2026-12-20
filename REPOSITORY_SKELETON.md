# Repository Skeleton & Setup Guide

## Repository Structure Template

This is the recommended folder and file structure for the AI DM Rules Engine module.

### Complete Tree

```
cbdm4pa-ai-dm/
│
├── src/
│   ├── core/
│   │   ├── rules-data/
│   │   │   ├── spells.ts                    # Spell entries (all levels)
│   │   │   ├── monster-templates.ts         # Creature stat blocks
│   │   │   ├── treasure-tables.ts           # Loot tables A-N
│   │   │   ├── class-abilities.ts           # Class-specific abilities
│   │   │   ├── alignment.ts                 # Alignment definitions
│   │   │   ├── equipment.ts                 # Weapons, armor, items
│   │   │   ├── formulas.ts                  # Combat formulas (THAC0, etc.)
│   │   │   └── index.ts                     # Export all data
│   │   │
│   │   ├── calculators/
│   │   │   ├── xp-calculator.ts
│   │   │   │   ├── calculateMonsterXP()
│   │   │   │   ├── calculatePartyXP()
│   │   │   │   └── calculateEncounterXP()
│   │   │   │
│   │   │   ├── cr-calculator.ts
│   │   │   │   ├── calculateDifficulty()
│   │   │   │   └── suggestMonsterCount()
│   │   │   │
│   │   │   ├── combat-calculator.ts
│   │   │   │   ├── calculateInitiative()
│   │   │   │   ├── calculateThac0()
│   │   │   │   ├── calculateAC()
│   │   │   │   └── calculateDamage()
│   │   │   │
│   │   │   ├── spell-resolver.ts
│   │   │   │   ├── resolveSpellDamage()
│   │   │   │   ├── resolveSpellEffect()
│   │   │   │   └── checkSpellSave()
│   │   │   │
│   │   │   ├── treasure-calculator.ts
│   │   │   │   └── calculateTreasureValue()
│   │   │   │
│   │   │   └── index.ts
│   │   │
│   │   ├── generators/
│   │   │   ├── encounter-builder.ts
│   │   │   │   ├── EncounterRequest interface
│   │   │   │   ├── buildEncounter()
│   │   │   │   ├── selectMonsters()
│   │   │   │   ├── balanceEncounter()
│   │   │   │   └── suggestTactics()
│   │   │   │
│   │   │   ├── npc-generator.ts
│   │   │   │   ├── NPCRequest interface
│   │   │   │   ├── generateNPC()
│   │   │   │   ├── generateStats()
│   │   │   │   ├── selectEquipment()
│   │   │   │   └── generatePersonality()
│   │   │   │
│   │   │   ├── treasure-roller.ts
│   │   │   │   ├── rollTreasure()
│   │   │   │   ├── rollCoins()
│   │   │   │   ├── rollItems()
│   │   │   │   └── rollMagical()
│   │   │   │
│   │   │   ├── dungeon-generator.ts
│   │   │   │   ├── generateRoom()
│   │   │   │   ├── generateEncounter()
│   │   │   │   └── suggestLayout()
│   │   │   │
│   │   │   └── index.ts
│   │   │
│   │   ├── advisors/
│   │   │   ├── balance-advisor.ts
│   │   │   │   ├── BalanceAnalysis interface
│   │   │   │   ├── analyzeEncounterBalance()
│   │   │   │   ├── assessPartyStrengths()
│   │   │   │   ├── assessPartyWeaknesses()
│   │   │   │   └── suggestAdjustments()
│   │   │   │
│   │   │   ├── pacing-advisor.ts
│   │   │   │   ├── PacingGuidance interface
│   │   │   │   ├── advisePacing()
│   │   │   │   ├── estimateRoundCount()
│   │   │   │   └── estimateDuration()
│   │   │   │
│   │   │   ├── ruling-advisor.ts
│   │   │   │   ├── RulingContext interface
│   │   │   │   ├── resolveRuling()
│   │   │   │   ├── suggestAlternatives()
│   │   │   │   └── checkEdgeCases()
│   │   │   │
│   │   │   ├── narrative-advisor.ts
│   │   │   │   ├── suggestNarrative()
│   │   │   │   └── suggestPacingTwists()
│   │   │   │
│   │   │   └── index.ts
│   │   │
│   │   └── index.ts                        # Export all core modules
│   │
│   ├── tools/
│   │   ├── dm-tools.ts                     # Tool definitions for Clawbot
│   │   │   ├── TOOL_QUERY_RULES
│   │   │   ├── TOOL_BUILD_ENCOUNTER
│   │   │   ├── TOOL_GENERATE_NPC
│   │   │   ├── TOOL_ANALYZE_BALANCE
│   │   │   ├── TOOL_ROLL_TREASURE
│   │   │   └── TOOL_RESOLVE_RULE
│   │   │
│   │   ├── validators.ts                  # Input validation for tools
│   │   │   ├── validateParty()
│   │   │   ├── validateMonster()
│   │   │   └── validateEncounter()
│   │   │
│   │   ├── formatters.ts                  # Output formatting
│   │   │   ├── formatSpell()
│   │   │   ├── formatMonster()
│   │   │   ├── formatEncounter()
│   │   │   └── formatToolResponse()
│   │   │
│   │   ├── handlers.ts                    # Tool invocation handlers
│   │   │   ├── handleQueryRules()
│   │   │   ├── handleBuildEncounter()
│   │   │   ├── handleGenerateNPC()
│   │   │   ├── handleAnalyzeBalance()
│   │   │   ├── handleRollTreasure()
│   │   │   └── handleResolveRule()
│   │   │
│   │   └── index.ts
│   │
│   ├── loaders/
│   │   ├── pdf-parser.ts                  # Extract text/tables from PDFs
│   │   │   ├── parsePdf()
│   │   │   ├── extractSpells()
│   │   │   ├── extractMonsters()
│   │   │   └── extractTables()
│   │   │
│   │   ├── rule-extractor.ts              # NLP/regex rules extraction
│   │   │   ├── RulePattern interface
│   │   │   ├── extractSpellEntry()
│   │   │   ├── extractMonsterStat()
│   │   │   └── extractFormula()
│   │   │
│   │   ├── schema-normalizer.ts           # Normalize to TypeScript interfaces
│   │   │   ├── normalizeSpell()
│   │   │   ├── normalizeMonster()
│   │   │   └── normalizeTreasure()
│   │   │
│   │   ├── conflict-resolver.ts           # Handle duplicates/contradictions
│   │   │   ├── findDuplicates()
│   │   │   └── resolveConflicts()
│   │   │
│   │   ├── data-seeder.ts                 # Load rules into DB
│   │   │   ├── seedSpells()
│   │   │   ├── seedMonsters()
│   │   │   └── seedTreasureTables()
│   │   │
│   │   └── index.ts
│   │
│   ├── db/
│   │   ├── connection.ts                  # DB connection setup
│   │   ├── schema.ts                      # Schema definitions (TypeORM)
│   │   │   ├── Spell entity
│   │   │   ├── Monster entity
│   │   │   ├── Treasure entity
│   │   │   ├── Class entity
│   │   │   └── RulingPrecedent entity
│   │   │
│   │   ├── migrations/
│   │   │   ├── 001-create-spells.ts
│   │   │   ├── 002-create-monsters.ts
│   │   │   └── [...]
│   │   │
│   │   ├── seeds/
│   │   │   ├── seed-core-spells.ts
│   │   │   ├── seed-core-monsters.ts
│   │   │   └── seed-treasures.ts
│   │   │
│   │   ├── queries.ts                     # Common DB queries
│   │   │   ├── findSpell()
│   │   │   ├── findMonstersInCR()
│   │   │   └── findTreasureTable()
│   │   │
│   │   └── index.ts
│   │
│   ├── api/
│   │   ├── server.ts                      # Express server setup
│   │   ├── routes.ts                      # REST endpoints
│   │   │   ├── POST /tools/query-rules
│   │   │   ├── POST /tools/build-encounter
│   │   │   ├── POST /tools/generate-npc
│   │   │   ├── POST /tools/analyze-balance
│   │   │   ├── POST /tools/roll-treasure
│   │   │   └── POST /tools/resolve-rule
│   │   │
│   │   ├── middleware.ts                  # Auth, logging, error handling
│   │   └── index.ts
│   │
│   ├── types/
│   │   ├── rules.ts                       # Rule data types
│   │   │   ├── Spell interface
│   │   │   ├── Monster interface
│   │   │   ├── Treasure interface
│   │   │   ├── Class interface
│   │   │   └── Ability interface
│   │   │
│   │   ├── encounter.ts                   # Encounter types
│   │   │   ├── Encounter interface
│   │   │   ├── EncounterRequest interface
│   │   │   ├── EncounterResponse interface
│   │   │   └── TacticalSuggestion interface
│   │   │
│   │   ├── character.ts                   # Character types
│   │   │   ├── Character interface
│   │   │   ├── Stats interface
│   │   │   ├── Equipment interface
│   │   │   └── NPC interface
│   │   │
│   │   ├── common.ts                      # Shared types
│   │   │   ├── Alignment enum
│   │   │   ├── Class enum
│   │   │   ├── DamageRoll interface
│   │   │   └── SaveThrow interface
│   │   │
│   │   └── index.ts
│   │
│   ├── utils/
│   │   ├── logger.ts                      # Logging utility
│   │   ├── errors.ts                      # Custom error classes
│   │   ├── validators.ts                  # General validators
│   │   ├── parsers.ts                     # String/number parsing
│   │   └── index.ts
│   │
│   └── index.ts                           # Main export
│
├── data/
│   ├── raw/
│   │   ├── phb-spells.pdf                 # Raw source PDFs
│   │   ├── dmg-tables.pdf
│   │   └── mm-monsters.pdf
│   │
│   ├── processed/
│   │   ├── spells-1st-level.yaml
│   │   ├── spells-2nd-level.yaml
│   │   ├── spells-3rd-level.yaml
│   │   ├── [...]
│   │   ├── monsters-common.yaml
│   │   ├── monsters-rare.yaml
│   │   ├── treasure-tables.yaml
│   │   ├── classes.yaml
│   │   ├── alignment.yaml
│   │   ├── equipment.yaml
│   │   └── formulas.yaml
│   │
│   ├── reference/
│   │   ├── d20-reference.json              # Quick lookup tables
│   │   ├── xp-tables.json
│   │   ├── saving-throws.json
│   │   └── ac-reference.json
│   │
│   └── README.md                           # Data source documentation
│
├── tests/
│   ├── unit/
│   │   ├── calculators.test.ts
│   │   ├── generators.test.ts
│   │   ├── advisors.test.ts
│   │   └── validators.test.ts
│   │
│   ├── integration/
│   │   ├── tools-integration.test.ts
│   │   ├── db-integration.test.ts
│   │   └── rules-accuracy.test.ts
│   │
│   ├── fixtures/
│   │   ├── mock-party.ts
│   │   ├── mock-monsters.ts
│   │   ├── mock-spells.ts
│   │   └── mock-encounters.ts
│   │
│   └── README.md                          # Testing guide
│
├── docs/
│   ├── RULES_REFERENCE.md                 # D&D 2E rules summary
│   ├── TOOL_DEFINITIONS.md                # Tool API documentation
│   ├── LAYER_SPECS.md                     # Layer 0-3 specifications
│   ├── INTEGRATION_GUIDE.md               # Clawbot integration guide
│   ├── API_SCHEMA.md                      # REST/GraphQL schema
│   ├── DATA_INGESTION.md                  # How to ingest new rules
│   ├── CALCULATOR_GUIDE.md                # Calculator math references
│   ├── TROUBLESHOOTING.md                 # Common issues & solutions
│   └── CHANGELOG.md                       # Version history & rules updates
│
├── scripts/
│   ├── ingest-pdf.ts                      # CLI to ingest rulebooks
│   ├── seed-db.ts                         # Seed database with rules
│   ├── validate-rules.ts                  # Validate rule data
│   ├── generate-reference.ts              # Generate lookup tables
│   └── benchmark.ts                       # Performance benchmarks
│
├── .github/
│   ├── workflows/
│   │   ├── test.yml                       # Run tests on PR
│   │   ├── lint.yml                       # Lint code
│   │   └── rules-validation.yml           # Validate rule accuracy
│   │
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       ├── rule_addition.md
│       └── new_tool.md
│
├── config/
│   ├── default.env                        # Default config
│   ├── test.env                           # Test config
│   └── production.env                     # Production config
│
├── .eslintrc.json                         # ESLint config
├── .prettierrc.json                       # Prettier config
├── jest.config.ts                         # Jest config
├── tsconfig.json                          # TypeScript config
├── package.json                           # Dependencies & scripts
├── package-lock.json                      # Locked dependencies
│
├── Dockerfile                             # Docker image
├── docker-compose.yml                     # Local dev environment
│
├── README.md                              # Project readme
├── CONTRIBUTING.md                        # Contribution guide
├── LICENSE                                # MIT or appropriate license
│
└── .gitignore                             # Git ignore rules
```

---

## Package.json Template

```json
{
  "name": "cbdm4pa-ai-dm",
  "version": "0.1.0",
  "description": "AI DM Rules Engine for D&D 2E - Clawbot skill module",
  "main": "dist/src/index.js",
  "types": "dist/src/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "ts-node src/index.ts",
    "start": "node dist/src/index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint src tests --ext .ts",
    "lint:fix": "eslint src tests --ext .ts --fix",
    "format": "prettier --write 'src/**/*.ts' 'tests/**/*.ts'",
    "db:migrate": "ts-node scripts/migrate.ts",
    "db:seed": "ts-node scripts/seed-db.ts",
    "ingest:pdf": "ts-node scripts/ingest-pdf.ts",
    "validate:rules": "ts-node scripts/validate-rules.ts",
    "generate:reference": "ts-node scripts/generate-reference.ts",
    "benchmark": "ts-node scripts/benchmark.ts",
    "clean": "rm -rf dist coverage",
    "typecheck": "tsc --noEmit"
  },
  "keywords": [
    "d&d",
    "2e",
    "dnd",
    "clawbot",
    "dm-assistant",
    "rules-engine",
    "encounter-builder"
  ],
  "author": "Kenneth-CSU",
  "license": "MIT",
  "dependencies": {
    "axios": "^1.6.0",
    "dotenv": "^16.0.0",
    "express": "^4.18.0",
    "typeorm": "^0.3.0",
    "pg": "^8.11.0",
    "redis": "^5.0.0",
    "pdfjs-dist": "^3.0.0",
    "yaml": "^2.0.0",
    "uuid": "^9.0.0",
    "winston": "^3.11.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/express": "^4.17.0",
    "@types/jest": "^29.0.0",
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "eslint": "^8.45.0",
    "prettier": "^3.0.0",
    "jest": "^29.0.0",
    "ts-jest": "^29.0.0",
    "ts-node": "^10.9.0",
    "typescript": "^5.1.0",
    "supertest": "^6.3.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

---

## TypeScript Config Template

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "types": ["jest", "node"],
    "baseUrl": "./",
    "paths": {
      "@/*": ["src/*"],
      "@types/*": ["src/types/*"],
      "@core/*": ["src/core/*"],
      "@tools/*": ["src/tools/*"],
      "@utils/*": ["src/utils/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

---

## Initial Files to Create First

**Phase 1 - Minimum Setup**:

1. `src/index.ts` - Main export
2. `src/types/index.ts` - Base type definitions
3. `src/core/index.ts` - Export core layers
4. `src/core/rules-data/index.ts` - Rules data exports
5. `src/tools/dm-tools.ts` - Tool definitions
6. `tests/fixtures/mock-data.ts` - Test mocks
7. `package.json` - Dependencies
8. `tsconfig.json` - TypeScript config
9. `README.md` - Project documentation
10. `.github/workflows/test.yml` - CI/CD

**Data Files to Create**:

1. `data/processed/core-spells.yaml` - 1st level spells (sample)
2. `data/processed/core-monsters.yaml` - Common monsters (sample)
3. `data/processed/formulas.yaml` - Combat formulas

---

## Directory Creation Command

```bash
mkdir -p cbdm4pa-ai-dm/{src,data,tests,docs,scripts,.github/workflows}
mkdir -p cbdm4pa-ai-dm/src/{core,tools,loaders,db,api,types,utils}
mkdir -p cbdm4pa-ai-dm/src/core/{rules-data,calculators,generators,advisors}
mkdir -p cbdm4pa-ai-dm/tests/{unit,integration,fixtures}
mkdir -p cbdm4pa-ai-dm/data/{raw,processed,reference}
mkdir -p cbdm4pa-ai-dm/db/{migrations,seeds}
```

---

## Next: Initial Type Definitions

See the companion file `INITIAL_TYPES.md` for the TypeScript interface stubs to populate `src/types/`.
