# Recipe: React

XP from a React component. Live: [the demo](https://baryodev.github.io/dopaminejs/) shows the same rewards from HTML attributes.

```bash
npm install dopaminejs dopaminejs-react
```

Wrap the tree in `RewardsProvider` and call `useRewards()` below it. The test builds elements with `React.createElement`, and JSX is the same thing. The test runs it against stand-ins for React, not a real renderer.

```js
import React from 'react';
import { RewardsProvider, useRewards } from 'dopaminejs-react';

function LessonDone() {
    const { addXP } = useRewards();
    return React.createElement('button', { onClick: () => addXP(50, 'lesson complete') }, 'Mark as done');
}

function Lesson() {
    return React.createElement(RewardsProvider, null, React.createElement(LessonDone));
}
```

From tests/ReactProvider.test.js.

`addXP(amount, reason)` passes the reason to the `xp_gained` event. Call it from an event handler, not during render. See [React](React) for everything the hook returns.
