# Known Gaps

Things the code does not do, or does differently from what a name or a type suggests. Checked against 2.3.0. Each pairs with the page that covers the feature.

## Engine type declarations differ from the runtime

`types/index.d.ts` is checked for which names it declares, not for every member's shape. Three engine members are declared differently from how they behave:

| Member | Declared | Runtime |
|---|---|---|
| `GameObject` position | `position: Vector2` | `x` and `y` on the object |
| `Collider.getBounds()` | `{ x, y, width, height }` | `{ left, right, top, bottom }` for a box, `{ x, y, radius }` for a circle |
| `Physics.checkOverlap()` | `GameObject \| null` | an array of colliders |

`ParticleConfig` also leaves out `angle` and types `color` as a string only. The runtime accepts an array of strings.

The runtime is what the [Engine](Engine) and [Particles](Particles) pages describe. In TypeScript, a cast is needed at those three points for now.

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

`docs/MIGRATION.md` shows a sound pack passed as `customSounds` and a `setSoundPack` call. Neither works. The [Migration](Migration) page here is the corrected version.
