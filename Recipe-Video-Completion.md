# Recipe: video completion

Give XP and a celebration when a video plays to the end. Live: [course section of the demo](https://baryodev.github.io/dopaminejs/#course).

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

Put the reward on the video. `ended` fires when it finishes:

```html
<video id="lesson" src="lesson.webm" controls playsinline preload="metadata"
       data-dopamine-on="ended" data-dopamine-xp="50" data-dopamine-achievement="lesson_done"
       data-dopamine-celebrate="certificate"
       data-dopamine-certificate-title="Intro to Gardening"
       data-dopamine-certificate-recipient="A. Learner"
       data-dopamine-certificate-date="26 November 2026"
       data-dopamine-certificate-issuer="Demo Academy"></video>
```

From demo/index.html.

This page uses its own achievement, so it builds the host itself. If you only want XP and a celebration, use `data-dopamine-xp` and `data-dopamine-celebrate` on the video and add `data-dopamine-auto` to the script tag instead. See the README section "Rewards from HTML attributes".

The achievement `lesson_done` has to exist on the host. This is the script that defines it and starts `auto`:

```html
<script>
const progress = new Dopamine.RewardSystem(new Dopamine.DataService(), {
    builtinAchievements: false,
    achievements: {
        lesson_done: { name: 'Lesson complete', description: 'Watched a lesson to the end', icon: '\u{1F393}', xp: 25, check: () => false },
        tutorial_badge: { name: 'Tutorial finished', description: 'Finished every step', icon: '\u{1F396}', xp: 25, check: () => false }
    }
});
const host = Dopamine.createDopamine({ progress });
Dopamine.auto({ host });

document.getElementById('signup').addEventListener('submit', (event) => event.preventDefault());
document.getElementById('skip').addEventListener('click', () => {
    const video = document.getElementById('lesson');
    video.currentTime = Math.max(0, (video.duration || 4) - 0.3);
    video.play();
});

host.ready.then(() => {
    const status = document.getElementById('status');
    status.textContent = 'dopaminejs 3.8.0 is running';
    status.setAttribute('data-ready', '3.8.0');
}).catch(() => {
    document.getElementById('status').textContent = 'dopaminejs failed to start';
});
</script>
```

From demo/index.html.

Each element rewards once per page load. Add `data-dopamine-repeat` to reward every time.
