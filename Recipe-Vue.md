# Recipe: Vue

XP from a Vue component, using the `dopaminejs` core. Live: [the demo](https://baryodev.github.io/dopaminejs/) shows the same rewards from HTML attributes.

```bash
npm install dopaminejs
```

Create the host in `setup` and dispose it when the component unmounts. Disposing removes its overlay:

```js
import { defineComponent, h, onUnmounted } from 'vue';
import { createDopamine } from 'dopaminejs';

const XPButton = defineComponent({
    props: { options: { type: Object, default: () => ({}) } },
    setup(props) {
        const host = createDopamine(props.options);
        onUnmounted(() => host.dispose());
        const finish = async () => {
            await host.ready;
            await host.progress.addXP(10);
        };
        return () => h('button', { onClick: finish }, 'Mark as done');
    }
});
```

From tests/VueHostComponent.test.js.

`options` goes to `createDopamine()`. Leave it out for the defaults. Create one host for the whole page, not one per component, if several components award XP: build it in the root component and pass it down with `provide` and `inject`.

With server rendering, create the host on mount, not in setup.
