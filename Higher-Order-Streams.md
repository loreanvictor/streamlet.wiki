The same way we can have _arrays of arrays_, we can have _streams of streams_:

```ts
import { iterable } from 'streamlets'

const higherOrderStream = iterable([
  iterable([1, 2, 3]),
  iterable([4, 5, 6]),
  iterable([7, 8, 9]),
])
```

The `flatten()` transform flattens higher order streams. It will 