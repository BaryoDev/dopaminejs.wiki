# Recipe: reading streak

Give XP when a reader reaches the end of a post, and show the streak toast. Live: [blog section of the demo](https://baryodev.github.io/dopaminejs/#blog).

Put this in the page. It loads dopaminejs 3.8.0 from jsDelivr, and the `integrity` values make the browser refuse a changed file:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/dopaminejs@3.8.0/dist/style.css"
      integrity="sha384-V+LoF/ktvub3CkT58OykQg4el30VrNFSAJwnQ/WExiuyxXf4HXsQ6l3K58Y923b8"
      crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/dopaminejs@3.8.0/dist/dopamine.all.global.js"
        integrity="sha384-MAjfDgRBUHoYdY5AFqXdS0IVb3+tb5CvBl8cnhAF/iYaTxOsgot8vY7C0Ch1gj8D"
        crossorigin="anonymous"></script>
```

Trimmed from demo/index.html.

`read` adds an invisible one pixel element as the last child of the article and fires when it scrolls into view:

```html
<article class="post" tabindex="0" aria-label="Sample post" data-dopamine-on="read" data-dopamine-xp="20" data-dopamine-celebrate="streak">
<p>Seeds need water, light and time. Most people give them the first two and run out of the third.</p>
<p>Start small. One pot on a windowsill is enough to learn how your light moves through the day.</p>
<p>Water in the morning. The soil dries slower, and you will notice a dry pot before the plant does.</p>
<p>Keep a note of what you did. Two lines a day shows you what worked when something goes wrong.</p>
<p>Do not move a plant every few days. It spends the week adjusting instead of growing.</p>
<p>Harvest a little at a time. A plant cut back lightly keeps producing for longer.</p>
<p>That is all. Come back tomorrow and read the next one to keep your streak.</p>
</article>
```

From demo/index.html.

The `streak` preset is the toast. The streak itself is counted by the core: one day with XP extends it, and a missed day resets it. Streaks use the reader's local calendar date. Start the host and `auto` with:

```js
const progress = new Dopamine.RewardSystem(new Dopamine.DataService(), {
    builtinAchievements: false,
    achievements: {
        lesson_done: { name: 'Lesson complete', description: 'Watched a lesson to the end', icon: '\u{1F393}', xp: 25, check: () => false },
        tutorial_badge: { name: 'Tutorial finished', description: 'Finished every step', icon: '\u{1F396}', xp: 25, check: () => false }
    }
});
const host = Dopamine.createDopamine({ progress });
Dopamine.auto({ host });
```

From demo/index.html.
