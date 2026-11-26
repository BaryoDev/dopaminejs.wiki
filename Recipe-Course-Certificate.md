# Recipe: course certificate

Show a certificate with Download, Print and Close after a lesson. Live: [course section of the demo](https://baryodev.github.io/dopaminejs/#course).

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

The `data-dopamine-certificate-*` attributes hold the fields. With `data-dopamine-celebrate="certificate"` the celebration plays first and the certificate opens after it:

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

The fields are `title`, `recipient`, `date`, `issuer` and `logo`. They are text.

The achievement the video names is defined here, before `auto` starts:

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
