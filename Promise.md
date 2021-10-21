```ts
function promise<T>(p: PromiseLike<T>): Source<T>
```

<br>

Emits the value of a given `Promise` (or any `PromiseLike`), when it resolves. If it rejects, will end the stream with an error.

```ts
import { promise, pipe, tap, observe } from 'streamlets'

const f = async () => Promise.resolve(42)

pipe(
  promise(f()),
  tap(console.log),
  observe
)

// > 42
```
```ts
import { promise, pipe, tap, finalize, observe } from 'streamlets'

const f = async () => Promise.reject('Something went wrong!')

pipe(
  promise(f()),
  tap(console.log),
  finalize(err => err && console.log('ERROR: ' + err)),
  observe
)

// > ERROR: Something went wrong!
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>