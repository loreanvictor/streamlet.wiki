```ts
function iterable<T>(iter: Iterable<T> | Iterator<T>): Source<T>
```


<br>

Emits values from given iterable (arrays, generators, etc.), when requested.

```ts
import { iterable, pipe, tap, iterate } from 'streamlets'

pipe(
  iterable([1, 2, 3, 4]),
  tap(console.log),
  iterate
)

// > 1
// > 2
// > 3
// > 4
```
With observe:
```ts
import { iterable, pipe, tap, observe } from 'streamlets'

const obs = pipe(
  iterable([1, 2, 3, 4]),
  tap(console.log),
  observe
)

obs.request()
// > 1

obs.request()
// > 2
```
With a generator:
```ts
import { iterable, pipe, tap, iterate } from 'streamlets'

function* gen() {
  yield 1
  yield 2
  yield 3
}

pipe(
  iterable(gen()),
  tap(console.log),
  iterate
)

// > 1
// > 2
// > 3
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-iterable-wrjnh?file=/src/index.js)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>

