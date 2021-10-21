```ts
function event(node: EventTarget, name: string, options?: boolean | AddEventListenerOptions): Source<Event>
```

<br>

Listens to specified DOM events on given HTML element, and emits them.


<details><summary>HTML Code</summary>

```html
<button>Click Me!</button>
<div></div>
```

</details>

```ts
import { pipe, event, scan, observe, tap } from 'streamlets'

const button = document.querySelector('button')
const div = document.querySelector('div')

pipe(
  event(button, 'click'),
  scan(c => c + 1, 0),
  tap(count => div.textContent = `Clicked ${count} times.`),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-event-mgtzx?file=/script.js)

</div>

>💡 `event()` also accepts the same `options` as [`addEventListener()`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener):
>
> ```ts
> pipe(
>   event(window, 'scroll', { passive: true }),
>   // ...
> )
> ```

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>