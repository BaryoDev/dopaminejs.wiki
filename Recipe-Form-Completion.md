# Recipe: form completion

XP when a form is submitted. Live: [form section of the demo](https://baryodev.github.io/dopaminejs/#form).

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

```html
<form id="signup" data-dopamine-on="submit" data-dopamine-xp="15">
<label for="email">Email</label>
<input id="email" type="email" placeholder="you@example.com" required>
<p><button type="submit">Subscribe</button></p>
</form>
```

From demo/index.html.

`auto` hears the submit and awards the XP, but it never cancels the submit. Your page decides what happens next. The demo stops the page from navigating with this line of its script:

```js
document.getElementById('signup').addEventListener('submit', (event) => event.preventDefault());
```

From demo/index.html.

If the form navigates away on submit, the page may unload before the XP is saved. Keep the user on the page, as the demo does, or award the XP on the next page.
