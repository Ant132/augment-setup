# Repo Rules — Pulse Architect

> This file guides AI agents (Augment, Claude, etc.) on how to navigate and edit this codebase.
> Keep under 300 lines. Update when architecture changes.

## What This Is

Capacitor + Phaser 3 mobile game. TypeScript, Vite, portrait-only.
One-tap rhythm game — player locks pulsing energy layers with timing.

## Architecture Overview

```
src/
├── main.ts              ← App entry point (initializes storage, audio, Phaser)
├── config/              ← Game config, scaling, visual theme
│   ├── gameConfig.ts    ← Phaser config, scene registration
│   ├── scale.ts         ← DPR, game dimensions, S() scale helper
│   └── visualTheme.ts   ← Colors, sizes, timing constants
├── scenes/              ← Phaser scenes (lifecycle managers)
│   ├── SplashScene.ts   ← Initial splash screen
│   ├── BootScene.ts     ← Asset loading, setup
│   ├── GameScene.ts     ← Main gameplay loop
│   └── UIScene.ts       ← HUD overlay (score, stability, controls)
├── core/                ← Game systems (pure logic, no rendering)
│   ├── PulseTiming.ts   ← Pulse oscillation & lock quality math
│   ├── ScoreSystem.ts   ← Scoring, streaks, multipliers
│   ├── StabilitySystem.ts ← Structural pressure / failure threshold
│   ├── DifficultySystem.ts ← Progressive difficulty ramping
│   ├── GameEvents.ts    ← Event bus (typed Phaser events)
│   ├── AudioManager.ts  ← Sound playback
│   ├── HapticManager.ts ← Capacitor haptic feedback
│   ├── ATTManager.ts    ← iOS App Tracking Transparency
│   ├── SafeTapHandler.ts ← Input debouncing
│   ├── UIStateManager.ts ← Overlay state machine
│   ├── BackButtonManager.ts ← Android back button
│   └── ads/             ← AdMob integration (consent, interstitial, banner)
├── entities/            ← Visual game objects (Phaser GameObjects)
│   ├── PulseLayer.ts    ← Main gameplay element (pulsing ring)
│   ├── AmbientBackground.ts
│   ├── TapFeedback.ts, LockFeedback.ts
│   ├── InstabilityEffects.ts, CollapseSequence.ts
│   └── *Overlay.ts      ← Start, Pause, GameOver, Settings, HowToPlay, Continue
└── utils/               ← Helpers (textures, storage, text rendering)
```

## Entry Points by Task Type

- **Gameplay mechanics**: Start at `src/core/PulseTiming.ts`, `GameScene.ts`
- **UI/overlays**: Start at `src/entities/*Overlay.ts`, `UIScene.ts`
- **Visual effects**: Start at `src/entities/`, `src/utils/LayerTextures.ts`
- **Ads/monetization**: Start at `src/core/ads/`
- **Config/tuning**: Start at `src/config/`
- **Native platform**: Start at `capacitor.config.ts`, `ios/`, `android/`

## Editing Rules

- Do NOT edit files under `ios/` or `android/` unless explicitly asked
- Do NOT edit generated Capacitor plugin files
- All game constants live in `src/config/` — don't hardcode values in scenes/entities
- Use `S()` scale helper from `src/config/scale.ts` for all sizes
- Use `GameEvents` for cross-system communication, never direct references
- Overlays extend Phaser.GameObjects.Container — follow existing overlay patterns
- Audio is optional — visual clarity must work without sound
- All rendering is procedural — no external image assets for gameplay elements

## Patterns to Follow

- Core systems are singletons (e.g., `export const scoreSystem = new ScoreSystem()`)
- Scenes communicate via `GameEvents` typed event bus
- Overlays follow: create → show/hide → destroy lifecycle
- Use `withHighDPI()` wrapper for all Phaser text objects
- Import paths use `@/` alias (maps to `src/`)

## Do Not

- Add external art assets for gameplay (procedural only)
- Introduce physics engines or ECS frameworks
- Add multiplayer, networking, or server-side code
- Modify the pulse timing math without understanding `PulseTiming.ts` fully
- Run `cap sync` without building first (`npm run build` then `cap sync`)

<!-- ====================================================================== -->
<!-- BOILERPLATE TEMPLATES FOR OTHER REPO TYPES                             -->
<!-- ====================================================================== -->
<!--
HOW TO USE THESE TEMPLATES:
1. Copy this entire CLAUDE.md to a new repo
2. Delete everything above this comment block (the Pulse Architect section)
3. Uncomment the template matching your repo type below
4. Fill in the placeholders (marked with {{PLACEHOLDER}})
5. Delete the templates you don't need
6. Tell the AI agent: "Read CLAUDE.md and adjust it for this repo's actual structure"
-->

<!-- ===== TEMPLATE: NEXT.JS + STORYBLOK ===================================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

Next.js application with Storyblok CMS integration.
{{BRIEF_DESCRIPTION — e.g. "Marketing site for X" or "E-commerce platform"}}

## Architecture Overview

- `src/app/` or `pages/` — Next.js routes (App Router / Pages Router)
- `src/components/` — React components
  - `src/components/storyblok/` — Storyblok-mapped components
- `src/lib/` — Utilities, API clients, helpers
- `src/lib/storyblok/` — Storyblok client config, type mappings
- `src/styles/` — CSS/SCSS/Tailwind
- `src/types/` — TypeScript type definitions
- `public/` — Static assets

## Entry Points by Task Type

- **Pages/routing**: Start at `src/app/` (or `pages/`)
- **Storyblok components**: Start at `src/components/storyblok/`
- **API calls**: Start at `src/lib/`
- **Styling**: Start at `src/styles/` or component-level styles
- **Types**: Start at `src/types/`

## Editing Rules

- Storyblok components must be registered in `{{STORYBLOK_SETUP_FILE}}`
- Do NOT edit generated Storyblok type files
- All API calls go through the centralized client in `src/lib/`
- Follow existing component patterns (check similar components first)
- Use ISR/SSG where possible — avoid unnecessary client components
- Environment variables: never hardcode Storyblok tokens

## Patterns to Follow

- {{LIST_KEY_PATTERNS — e.g. "CSS Modules for styling", "Zustand for state"}}
- Storyblok Rich Text: use the shared renderer in `src/components/storyblok/`
- Data fetching: use `fetchStoryblokData()` helper, not direct API calls

## Do Not

- Add `"use client"` unless component genuinely needs client-side interactivity
- Edit `storyblok-component-types.d.ts` manually (it's generated)
- Put business logic in page components (extract to lib/)
- Install new CSS frameworks without discussion

======================================================================= -->

<!-- ===== TEMPLATE: NEXT.JS + STORYBOOK ===================================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

Next.js application with Storybook for component development.
{{BRIEF_DESCRIPTION}}

## Architecture Overview

- `src/app/` — Next.js App Router pages
- `src/components/` — React components
  - Organized by: {{atoms/molecules/organisms OR feature-folders OR flat}}
- `.storybook/` — Storybook configuration
- `src/stories/` or co-located `*.stories.tsx` — Story files

## Entry Points by Task Type

- **Component work**: Start at `src/components/`, check co-located `.stories.tsx`
- **Pages**: Start at `src/app/`
- **Storybook config**: Start at `.storybook/`

## Editing Rules

- Every new UI component MUST have a co-located `.stories.tsx`
- Stories should cover: default, variants, edge cases (empty/loading/error)
- Follow existing component API patterns (props interface naming, etc.)
- {{ADD_PROJECT_SPECIFIC_RULES}}

======================================================================= -->

<!-- ===== TEMPLATE: GRAPHQL PROJECT (Next.js or .NET) =====================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

{{BRIEF_DESCRIPTION — e.g. "Next.js app with GraphQL API" or ".NET GraphQL service"}}

## Architecture Overview

### If Next.js + GQL client:
- `src/graphql/` — Queries, mutations, fragments
- `src/generated/` — Codegen output (DO NOT EDIT)
- `codegen.ts` or `codegen.yml` — GraphQL codegen config

### If .NET GQL server:
- `{{PROJECT}}/Schema/` — GraphQL type definitions
- `{{PROJECT}}/Resolvers/` — Query/Mutation resolvers
- `{{PROJECT}}/DataLoaders/` — Batch data loading

## Editing Rules

- NEVER edit files in `src/generated/` or `**/__generated__/`
- After changing `.graphql` files, run codegen: `{{CODEGEN_COMMAND}}`
- Queries/mutations must be co-located with the feature that uses them
- {{ADD_PROJECT_SPECIFIC_RULES}}

======================================================================= -->

<!-- ===== TEMPLATE: .NET SOLUTION =========================================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

.NET solution with {{NUMBER}} projects.
{{BRIEF_DESCRIPTION — e.g. "Microservice for user management" or "Monolith API"}}

## Architecture Overview

- `{{SOLUTION_NAME}}.sln` — Solution file
- `src/{{PROJECT}}.Api/` — API layer (controllers, endpoints)
- `src/{{PROJECT}}.Domain/` — Domain models, interfaces, business logic
- `src/{{PROJECT}}.Infrastructure/` — Data access, external services
- `src/{{PROJECT}}.Application/` — Use cases, CQRS handlers, DTOs
- `tests/` — Unit and integration tests

## Entry Points by Task Type

- **API endpoints**: Start at `Controllers/` or `Endpoints/`
- **Business logic**: Start at `Domain/` or `Application/`
- **Data access**: Start at `Infrastructure/Repositories/`
- **Configuration**: Start at `Program.cs`, `appsettings.json`
- **GraphQL** (if applicable): Start at `Schema/`, `Resolvers/`

## Editing Rules

- Follow Clean Architecture / Onion layers — dependencies point inward
- Domain layer has NO external dependencies
- All DB access goes through repository interfaces defined in Domain
- Use MediatR/CQRS pattern for commands/queries (if project uses it)
- Do NOT edit `Migrations/` manually — use `dotnet ef migrations add`
- Do NOT modify `*.Designer.cs` files (auto-generated)

## Patterns to Follow

- {{LIST_PATTERNS — e.g. "Repository pattern", "MediatR handlers", "FluentValidation"}}
- Dependency injection: register in `Program.cs` or `ServiceCollectionExtensions`
- Error handling: use `Result<T>` pattern or middleware, not try-catch everywhere

## Do Not

- Put business logic in controllers
- Reference Infrastructure from Domain
- Add NuGet packages without discussion
- Skip writing repository interface in Domain when adding new data access

======================================================================= -->

<!-- ===== TEMPLATE: REACT NATIVE + EXPO ===================================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

React Native + Expo application.
{{BRIEF_DESCRIPTION}}

## Architecture Overview

- `app/` — Expo Router screens (file-based routing)
- `src/components/` — Reusable React Native components
- `src/hooks/` — Custom hooks
- `src/services/` — API clients, native module wrappers
- `src/store/` — State management ({{Zustand/Redux/Context}})
- `src/types/` — TypeScript types
- `src/navigation/` — Navigation config (if not using Expo Router)
- `assets/` — Images, fonts

## Entry Points by Task Type

- **Screens**: Start at `app/` (Expo Router) or `src/screens/`
- **Components**: Start at `src/components/`
- **API/data**: Start at `src/services/`
- **State**: Start at `src/store/`
- **Native modules**: Start at `src/services/` or `modules/`

## Editing Rules

- Follow existing navigation patterns exactly
- Use themed components from `src/components/ui/` — don't create one-off styled views
- All API calls go through the centralized client
- Platform-specific code: use `Platform.select()` or `.ios.ts`/`.android.ts` suffixes
- Test on both iOS and Android before considering done

## Do Not

- Use `react-native` CLI commands in an Expo project
- Install native modules without checking Expo compatibility
- Hardcode colors — use the theme system
- Skip handling safe areas (use SafeAreaView or insets)

======================================================================= -->

<!-- ===== TEMPLATE: NPM PACKAGE ===========================================

# Repo Rules — {{PROJECT_NAME}}

## What This Is

NPM package for use in Next.js applications.
{{BRIEF_DESCRIPTION — e.g. "Shared UI component library" or "API client SDK"}}

## Architecture Overview

- `src/` — Source code
- `src/index.ts` — Public API (barrel exports)
- `src/components/` or `src/lib/` — Implementation
- `tests/` — Test files
- `dist/` or `lib/` — Build output (DO NOT EDIT)

## Entry Points by Task Type

- **Public API changes**: Start at `src/index.ts`
- **Implementation**: Start at `src/`
- **Build config**: Start at `tsconfig.json`, `rollup.config.*`, or `tsup.config.*`

## Editing Rules

- Every public export MUST be re-exported from `src/index.ts`
- Maintain backwards compatibility — no breaking changes without version bump
- Keep bundle size minimal — avoid heavy dependencies
- All types must be exported for consumers

## Do Not

- Add dependencies that consumers would need to install separately (use peerDependencies)
- Edit build output in `dist/`
- Remove or rename public exports without major version bump

======================================================================= -->

