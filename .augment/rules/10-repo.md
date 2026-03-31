# Repo Rules — Pulse Architect (Capacitor + Phaser 3)

> Repo-specific agent guidance. Works alongside `00-global-always.md`.
>
> **FOR OTHER REPOS:** Delete everything below and replace with your repo's
> specifics. Use the CLAUDE.md boilerplate templates as a starting point.
> This file should answer: "Where do I start?" and "What should I not touch?"

## Quick Orientation

- **Engine:** Phaser 3 (TypeScript, Vite, portrait-only mobile game)
- **Platform:** Capacitor (iOS + Android wrappers)
- **Entry:** `src/main.ts` → `SplashScene` → `BootScene` → `GameScene` + `UIScene`

## Where to Start

| Task type          | Start here                                      |
|--------------------|------------------------------------------------|
| Gameplay mechanics | `src/core/PulseTiming.ts`, `src/scenes/GameScene.ts` |
| Scoring/difficulty | `src/core/ScoreSystem.ts`, `DifficultySystem.ts`     |
| UI overlays        | `src/entities/*Overlay.ts`, `src/scenes/UIScene.ts`  |
| Visual effects     | `src/entities/`, `src/utils/LayerTextures.ts`        |
| Config/tuning      | `src/config/visualTheme.ts`, `scale.ts`              |
| Ads/monetization   | `src/core/ads/`                                      |
| Native platform    | `capacitor.config.ts` (ask before touching ios/android) |

## Key Patterns

- Core systems are singletons: `export const scoreSystem = new ScoreSystem()`
- Cross-system communication via `GameEvents` typed event bus — never direct refs
- All sizes use `S()` scale helper from `src/config/scale.ts`
- Text uses `withHighDPI()` wrapper from `src/utils/HighDPIText.ts`
- Overlays extend `Phaser.GameObjects.Container` — follow existing pattern
- Constants live in `src/config/` — never hardcode in scenes/entities
- Import paths use `@/` alias (maps to `src/`)

## Do Not Touch

- `ios/` or `android/` directories unless explicitly asked
- Generated Capacitor plugin files
- Pulse timing math in `PulseTiming.ts` without full understanding
- Do not run `cap sync` without `npm run build` first
- Do not add external image assets — all rendering is procedural
- Do not introduce physics engines, ECS frameworks, or networking

