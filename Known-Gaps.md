# Known Gaps

Things the code does not do, or does differently from what a name or a type suggests. Checked against 2.3.1. Each pairs with the page that covers the feature.

## Type declarations

`types/index.d.ts` is written by hand. A test checks which names it declares, and the engine shapes fixed in 2.3.1 are pinned by a runtime test. Other member shapes are not checked against the runtime, so report a mismatch if you find one.

## Physics

- Box against circle is never detected.
- `onCollisionEnter` fires every fixed step while two colliders overlap, not once on entry. There is no exit callback.
- `EventBus.Events.COLLISION_ENTER` and `COLLISION_EXIT` exist as constants. Nothing emits them.
- `raycast` returns `null`. `setGravity` does nothing.
- Every pair of colliders is tested each step.

## Themes do not restyle the overlay

`dopaminejs-themes` sets `--dopamine-*` variables. The core stylesheet reads none of them. See [Themes](Themes).

## Sound

- `preloadSounds` does nothing before the audio context exists (before the first `play` or `playTone`), and it does not register its keys. Use `registerSound` at page load. See [Sound](Sound).
- Sound packs are tone definitions. Nothing in the core consumes them, and `SoundManager` has no `setSoundPack`. See [Plugin: Sound Packs](Plugin-Sound-Packs).

## Plugins

- `plugins.remove(name)` does not unregister systems. `FeedbackPlugin`, `WebGLParticlePlugin` and `HowlerAudioPlugin` leave their system registered. Call `systems.unregister` too.
- `WebGLParticlePlugin` registers nothing when WebGL is missing. Its log line mentions a canvas fallback that it does not set up.
- The WebGL particle system has no sprites, no `fire` and no `starBurst`, so it cannot be passed to `GameUI`.
- `BattlePassPlugin` keeps announced tiers in memory. They fire again after a reload.
- `RewardMiddleware` is not connected to `RewardSystem`. You call it yourself.
- `WebhookIntegration` does not retry a failed request.

## React

`dopaminejs-react` is not on npm. Its `addXP` drops the reason argument. See [React](React).

## Rewards

- One player per storage prefix. For several profiles on one device, give each its own `DataService` prefix.
- Levels never go down, even when XP is removed.
- `addXP` gets no streak multiplier. Only `recordGame` does.
- Progress is stored on the device. Nothing syncs between devices unless you supply a storage adapter that does.

## Docs in the repo

`docs/MIGRATION.md` on `main` is corrected. The copy of the themes README on npm (`dopaminejs-themes` 1.0.1) still does not say that the core stylesheet ignores the theme variables. See [Themes](Themes).
