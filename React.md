# React

`dopaminejs-react` is in the repo at `packages/dopaminejs-react`. It is not on npm yet, so `npm install dopaminejs-react` fails. This page describes the code as it stands, and a hook you can copy until the package ships.

It needs `react` 18 or newer and `dopaminejs` 2.x.

## What it provides

```jsx
import { RewardsProvider, useRewards } from 'dopaminejs-react';

function App() {
    return (
        <RewardsProvider config={{ achievements: {} }}>
            <Profile />
        </RewardsProvider>
    );
}

function Profile() {
    const { level, xp, progress, achievements, addXP } = useRewards();

    return (
        <div>
            <p>Level {level}, {xp} XP</p>
            <progress value={progress} max={1} />
            <p>{achievements.length} achievements</p>
            <button onClick={() => addXP(25)}>Earn 25</button>
        </div>
    );
}
```

### RewardsProvider

| Prop | Meaning |
|---|---|
| `config` | Passed to `RewardSystem`. See [Reward System](Reward-System). |
| `storage` | Passed to `DataService`. See [Storage and Saved State](Storage-and-Saved-State). |

The provider creates one `RewardSystem` when it mounts. Later changes to `config` or `storage` are ignored. Give the provider a new `key` to rebuild it.

### useRewards

| Field | Meaning |
|---|---|
| `player` | The player object |
| `level`, `xp` | From the player |
| `progress` | 0 to 1 inside the current level |
| `achievements` | Unlocked achievements |
| `addXP(amount)` | The reason argument is not passed through |
| `recordGame(gameName, result)` | |
| `unlockAchievement(id)` | |

- Called outside a provider, the hook throws.
- Until `init()` resolves, the state is `{ player: {}, level: 1, xp: 0, progress: 0, achievements: [] }`. An action called before the provider's effect has run returns `undefined`. After that it rejects until `init()` resolves.
- The state refreshes on `xp_gained`, `level_up`, `achievement_unlocked` and `streak_updated`.

## Until it is on npm

The same thing in your own code, with the core package only:

```jsx
import { useEffect, useRef, useState } from 'react';
import { RewardSystem, DataService } from 'dopaminejs';

export function useRewardSystem(config) {
    const ref = useRef(null);
    const [state, setState] = useState({ ready: false, level: 1, xp: 0, progress: 0 });

    useEffect(() => {
        const rewards = new RewardSystem(new DataService(), config);
        ref.current = rewards;
        let mounted = true;

        const sync = () => {
            if (!mounted) return;
            setState({
                ready: true,
                level: rewards.player.level,
                xp: rewards.player.xp,
                progress: rewards.getXPForNextLevel().progress
            });
        };

        rewards.init().then(sync);
        const stops = ['xp_gained', 'level_up', 'achievement_unlocked', 'streak_updated']
            .map((event) => rewards.on(event, sync));

        return () => {
            mounted = false;
            stops.forEach((stop) => stop());
        };
    }, []);

    return { ...state, rewards: ref.current };
}
```

## The overlay in React

`GameUI` and `ParticleSystem` create DOM in their constructors. Create them in an effect and destroy them in its cleanup:

```jsx
useEffect(() => {
    const particles = new ParticleSystem();
    const ui = new GameUI(particles);
    return () => {
        ui.destroy();
        particles.destroy();
    };
}, []);
```
