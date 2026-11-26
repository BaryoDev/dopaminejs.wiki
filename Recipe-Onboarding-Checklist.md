# Recipe: onboarding checklist

XP for each step, and a badge for the last one. Live: [docs section of the demo](https://baryodev.github.io/dopaminejs/#docs).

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

Each button rewards once. The last one also unlocks the achievement and shows the `milestone` toast:

```html
<ol>
<li>Install the package. <button type="button" aria-label="Done with step 1" data-dopamine-on="click" data-dopamine-xp="10">Done</button></li>
<li>Add the script tag. <button type="button" aria-label="Done with step 2" data-dopamine-on="click" data-dopamine-xp="10">Done</button></li>
<li>Add a data attribute. <button type="button" aria-label="Done with step 3" data-dopamine-on="click" data-dopamine-xp="10"
    data-dopamine-achievement="tutorial_badge" data-dopamine-celebrate="milestone">Done</button></li>
</ol>
```

From demo/index.html.

The `tutorial_badge` achievement is defined in the page script:

```js
const progress = new Dopamine.RewardSystem(new Dopamine.DataService(), {
    builtinAchievements: false,
    achievements: {
        lesson_done: { name: 'Lesson complete', description: 'Watched a lesson to the end', icon: '\u{1F393}', xp: 25, check: () => false },
        tutorial_badge: { name: 'Tutorial finished', description: 'Finished every step', icon: '\u{1F396}', xp: 25, check: () => false }
    }
});
```

From demo/index.html.
