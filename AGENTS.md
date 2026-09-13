# Recipe Scrapers

## Project Overview

TypeScript port of [recipe-scrapers](https://github.com/hhursev/recipe-scrapers) (Python, ~580 scrapers).
Fork of [recipe-scrapers-js](https://github.com/nerdstep/recipe-scrapers-js) by @nerdstep.
Goal: contribute upstream PRs to reach near feature parity with the Python project.

## Tech Stack

- **Runtime**: Bun
- **Language**: TypeScript (ESM-only)
- **HTML parsing**: Cheerio
- **Validation**: Zod v4
- **Build**: tsdown
- **Lint**: Biome (double quotes, tabs, semicolons always, trailing commas, lineWidth 100)
- **Test**: `bun test` (fixture-based)

### Dependencies
- `cheerio` — HTML parsing and CSS selector queries (core)
- `zod` — Schema validation and runtime type parsing (core)
- `jsonrepair` — Fallback for malformed JSON-LD on recipe sites
- `iso8601-duration` — Parse ISO 8601 durations (PT1H30M → minutes)
- `parse-ingredient` — Optional post-processor for structured ingredient parsing

## Architecture

Plugin-based extraction chain:
1. **ExtractorPlugins** (sorted by priority desc): SchemaOrgPlugin (90), OpenGraphPlugin (60)
2. **Site-specific extractors** (overrides in scraper subclass via `extractors` property)
3. **Default values** fallback
4. **PostProcessorPlugins**: HtmlStripper, optional IngredientParser

Key files:
- `src/abstract-scraper.ts` — Base class, all scrapers extend this
- `src/recipe-extractor.ts` — Orchestrates field extraction
- `src/plugin-manager.ts` — Manages plugin registration and ordering
- `src/scrapers/_index.ts` — Scraper registry (host → class mapping)
- `src/types/recipe.interface.ts` — RecipeData, RecipeFields, RecipeObject types
- `src/schemas/recipe.schema.ts` — Zod validation schema
- `src/utils/ingredients.ts` — groupIngredients(), ingredient grouping utils

## Adding a New Scraper

1. Create `src/scrapers/<name>.ts`:
   ```ts
   import { AbstractScraper } from '@/abstract-scraper'

   export class MyScraper extends AbstractScraper {
     static host() {
       return 'example.com'
     }

     extractors = {}
   }
   ```
2. Register in `src/scrapers/_index.ts`
3. Add test fixtures in `test-data/<host>/`:
   - `<name>.testhtml` — HTML page with JSON-LD/Schema.org data
   - `<name>.json` — Expected output from `toRecipeObject()`

For custom overrides, define extractors as bound methods:
```ts
extractors = {
  ingredients: this.ingredients.bind(this),
}

protected ingredients(prevValue: RecipeFields['ingredients'] | undefined): RecipeFields['ingredients'] {
  // custom extraction logic using this.$ (Cheerio)
}
```

## Data Model

- `ingredients`: `IngredientGroup[]` — `{ name: string | null, items: { value: string }[] }`
- `instructions`: `InstructionGroup[]` — same structure
- `category`, `cuisine`, `keywords`, `equipment`, `dietaryRestrictions`: `Set<string>` internally → `string[]` in JSON
- `nutrients`, `reviews`: `Map<string, string>` internally → `Record<string, string>` in JSON

## Commands

- `bun test` — Run all tests
- `bun run lint` — Lint (biome + tsc)
- `bun run lint:fix` — Auto-fix lint issues
- `bun run build` — Build with tsdown
- `bun run fetch-test-data` — Download test data from Python project
- `bun run process-test-data` — Process downloaded test data

## Git Remotes

- `origin` — glarivie/recipe-scrapers (fork)
- `upstream` — nerdstep/recipe-scrapers-js (original)

## Conventions

- Never commit CLAUDE.md
- One PR per feature, each on its own branch from main
- Follow Biome lint rules strictly
- Reference Python implementations for new scrapers
- Always add test fixtures for new scrapers
