```ts
function combine<T>(...sources: Source<T>[]): Source<T[]>
```
```
            a:  ---1 ------2 -------3 --|
            b:  -x ---y -------z ----------w ---|
combine(a, b):  ---1x-1y---2y--2z---3z-----3w---|
```

<br>

Combines values coming from each source, and emits them as an array. Will wait for every source to emit once,
and then will emit every time a source emits, replacing the corresponding value in the emitted array. For example,
in the following code, no value will be displayed until the button is clicked at least once:

<details><summary>HTML Code</summary>

```html
<button>Click ME!</button>
<div></div>
```

</details>

```ts
import { pipe, event, interval, combine, scan, observe, tap } from 'streamlets'

const $btn = document.querySelector('button')
const $div = document.querySelector('div')

const clickCount = pipe(
  event($btn, 'click'),
  scan((c) => c + 1, 0)
)

pipe(
  combine(interval(1000), clickCount),
  tap((x) => ($div.textContent = `[${x}]`)),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-combine-v9cqn?file=/script.js)

</div>

> 💡 If one of the sources ends due to an error, the whole stream will be closed. If a source ends without an error,
> the combined stream will continue until all sources end their corresponding substreams.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>