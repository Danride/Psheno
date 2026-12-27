# Psheno AI 2.0 — Design

## Intent
Replace the current mostly probability-driven bot choices with readable, consistent tactical behavior while preserving the existing Psheno game loop and combat feel. The goal is for the 49 AI reapers to make visibly different decisions without turning the game into a different genre.

## Goals
- Give each bot a stable personality: Berserk, Tactician, Farmer, or Hunter.
- Choose actions from scored situational options rather than repeated independent random rolls.
- Evaluate nearby threats, vulnerable targets, bonuses, caterpillars, and harvestable wheat.
- Improve group behavior: avoid crowding, allow coordinated pressure on isolated targets, and retreat from overwhelming groups.
- Keep existing movement, weapon rotation, harvesting, combat, leveling, buffs, respawn, HUD, and rendering contracts intact.
- Keep decision-making inexpensive enough for roughly 49 bots on the existing Canvas 2D loop.

## Non-goals
- No new UI, player controls, weapons, damage rules, or bot-only buffs.
- No navigation mesh, pathfinding library, networking, or machine-learning dependency.
- No changes to player behavior or world generation.

## Constraints
- Preserve the existing TypeScript/Vite project and Engine API.
- Keep the existing bot state names farm/hunt/flee where possible.
- Personality is assigned once per bot and remains stable after respawn.
- Skill (0.5–1.5) influences decision interval, threat assessment, target scoring, and defensive timing, but must not make bots omniscient.
- Use bounded scans and lightweight scoring; no unbounded per-frame planning.

## Approaches
1. Add personality-specific branches directly inside Engine.botThink. Lowest setup cost, but it makes the already large engine harder to reason about and test.
2. Extract pure tactical scoring/decision helpers into a focused bot-ai module, then let Engine.botThink apply the selected action to movement/combat. Recommended: clearer boundaries, deterministic unit tests, and minimal impact on the rest of the engine.
3. Replace the AI with a behavior-tree framework. Rejected: dependency and abstraction overhead are disproportionate for four small behavior profiles and this game scale.

## Design
- Each non-player reaper receives one stable personality at creation.
- The AI evaluates candidate targets using distance, relative level/HP, nearby enemy count, ally support, current health, and personality weights.
- Berserk prefers viable fights; Tactician prefers advantageous fights and uses block/dash deliberately; Farmer prioritizes wheat and safe resource pickups; Hunter prioritizes isolated or weakened enemies.
- Group pressure is an emergent shared score: nearby allies improve the value of attacking the same target, while nearby enemy groups increase threat and can trigger retreat.
- Existing separation steering remains, but tactical target selection should avoid directing many bots toward the same low-value resource.
- Randomness is limited to small tie-breaking variation, not the primary action selector.

## Acceptance
- Personality assignment is stable and all four profiles can be observed in normal bot populations.
- The same situation and personality produce the same tactical score/decision when supplied the same inputs.
- Bots retreat from clearly overwhelming threats, choose safer resources when appropriate, and pursue favorable isolated targets.
- Existing combat and player controls are unchanged.
- `npm run typecheck`, `npm run build`, and the AI unit tests pass.
