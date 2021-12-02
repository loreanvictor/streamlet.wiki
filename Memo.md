```ts
function memo<R>(fn: ($: TrackFunc, _: TrackFunc) => R): Source<R>

type TrackFunc = <T>(source: Source<T>) => T
```
```
                     a:  -----4------6-----4-|
                     b:  -2-------2-----3------6--|
memo($ => $(a) % $(b)):  -----0------------1---4--|
```

<br>

Like [`expr()`](./expr), creates an expression of other sources, but with following differences:

- [`memo()`](./memo) only runs the expression when one of the actively tracked sources has emitted a value different from its last emitted value
- [`memo()`](./memo) only emits a new value when the expression returns a value different from its last result.

<br>

Example:

<details><summary>HTML Code</summary>

```html
<input type="number" id="a" />
<input type="number" id="b" />
<div></div>
```

</details>

```ts
import { pipe, event, memo, debounce, observe, tap, map } from 'streamlets'

const $a = document.querySelector('#a')
const $b = document.querySelector('#b')
const $div = document.querySelector('div')

const read = input => pipe(
  event(input, 'input'),
  map(() => parseInt(input.value, 10)),
  debounce(200)
)

const a = read($a)
const b = read($b)
let count = 0

pipe(
  memo(($) => $(a) % $(b)),
  tap(() => count++),
  tap(x => ($div.textContent = `(${count}) ${x}`)),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-memo-forked-97n29?file=/script.js)

</div>

> 👉 Read the entry on [`expr()`](./expr) for more details.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>