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

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>

