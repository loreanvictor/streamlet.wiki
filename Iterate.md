```ts
function iterate<T>(src: Source<T>): Iteration<T>
```
```ts
function iterateLater<T>(src: Source<T>): Iteration<T>
```

<br>

Creates an [`Iteration`](#iteration) and connects to given source, returning the created [`Iteration`](#iteration).
`iterate()` will start the stream when greeted, requesting data at start and after receiving data:

```ts
import { iterable, tap, iterate } from 'streamlets'

iterate(
  tap(
    iterable([1, 2, 3, 4]),
    console.log
  )
)

// > 1
// > 2
// > 3
// > 4
```