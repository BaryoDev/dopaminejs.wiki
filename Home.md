# DopamineJS

Gamification for any website: XP, levels, achievements and daily streaks, plus the confetti, particles, sound and UI overlay that go with them. It loads from one import, or from 3.4.0 one script tag. Course and training sites, blogs and docs, product onboarding, community and habit sites, web apps and games all use the same API.

The core package has no runtime dependencies and ships its own TypeScript declarations.

```bash
npm install dopaminejs
```

```javascript
import { RewardSystem, DataService } from 'dopaminejs';

const rewards = new RewardSystem(new DataService());
await rewards.init();

rewards.on('level_up', ({ oldLevel, newLevel }) => console.log(oldLevel, 'to', newLevel));

await rewards.addXP(250);

rewards.getXPForNextLevel();
// { total: 300, needed: 50, progress: 0.75 }
```

## Start here

- [Installation](Installation): packages, entry points, requirements.
- [Quick Start](Quick-Start): rewards only, rewards with the overlay, and the one-line facade.

## Recipes

Each recipe is code from the [live demo](https://baryodev.github.io/dopaminejs/) or from a test.

- [Video completion](Recipe-Video-Completion): XP and a celebration when a video ends.
- [Course certificate](Recipe-Course-Certificate): a certificate after a lesson.
- [Reading streak](Recipe-Reading-Streak): XP and a streak toast at the end of a post.
- [Onboarding checklist](Recipe-Onboarding-Checklist): XP per step and a badge.
- [Form completion](Recipe-Form-Completion): XP on submit.
- [React](Recipe-React): XP from a component.
- [Vue](Recipe-Vue): a host in a Vue component.

## The progression layer

- [Reward System](Reward-System): XP, the level curve, games, achievements, streaks.
- [Events](Events): every event, its payload, and the two event classes.
- [Storage and Saved State](Storage-and-Saved-State): where progress lives and how to move it.
- [Game UI](Game-UI): the overlay, popups and summary screen.
- [Particles](Particles): the canvas particle system.
- [Sound](Sound): synthesized and file-based sound.
- [Dopamine Facade](Dopamine-Facade): all of the above wired together.

## The engine

- [Engine](Engine): `Game`, `Scene`, `GameObject`, components, physics, input.
- [Writing a Plugin](Writing-a-Plugin): systems, plugins and their lifecycle.

## Packages

| Package | Version | Page |
|---|---|---|
| `dopaminejs` | 2.4.0 | this wiki |
| `dopaminejs-plugin-ecosystem` | 2.0.0 | [Plugin: Ecosystem](Plugin-Ecosystem) |
| `dopaminejs-plugin-feedback-effects` | 1.0.2 | [Plugin: Feedback Effects](Plugin-Feedback-Effects) |
| `dopaminejs-plugin-debug-overlay` | 1.0.1 | [Plugin: Debug Overlay](Plugin-Debug-Overlay) |
| `dopaminejs-plugin-webgl-particles` | 1.1.2 | [Plugin: WebGL Particles](Plugin-WebGL-Particles) |
| `dopaminejs-plugin-howler-audio` | 1.0.0 | [Plugin: Howler Audio](Plugin-Howler-Audio) |
| `dopaminejs-plugin-sound-packs` | 1.0.0 | [Plugin: Sound Packs](Plugin-Sound-Packs) |
| `dopaminejs-themes` | 1.0.2 | [Themes](Themes) |
| `dopaminejs-react` | 1.0.0 | [React](React) |

## Reference

- [Security](Security): what the library protects and what it cannot.
- [Migration](Migration): v1 to v2, the retired `dopaminejs-plugins` bundle, ecosystem 1 to 2.
- [Known Gaps](Known-Gaps): things the code does not do yet.
- [Development](Development): commands, tests and repo rules.
- [Releasing](Releasing): how a tag becomes an npm release.

## Licence

`dopaminejs` is MPL-2.0. The plugins, themes and React packages are MIT.
