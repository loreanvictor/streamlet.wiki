```ts
function observe<T>(src: Source<T>): Observation<T>
```
```ts
function observeLater<T>(src: Source<T>): Observation<T>
```

<br>

Creates an [`Observation`](#observation) sink and connects it to given source by default, returning
the created [`Observation`](#observation). `observe()` will start the stream when greeted, and wait for
the source to push values:

```ts
import { interval, tap, observe } from 'streamlets'

observe(
  tap(
    interval(1000),
    console.log
  )
)

// > 0
// > 1
// > 2
// ...
```
```ts
import { pipe, Subject, tap, observe } from 'streamlets'

const sub = new Subject()

pipe(
  sub,
  tap(console.log),
  observe
)

sub.receive(1)
// > 1

sub.receive('AAA')
// > AAA
```
<br>

An [`Observation`](#observation) does NOT pull values from source, so observing pullable sources has no result. Use [`iterate()`](./iterate) for pullable sources instead.

```ts
import { pipe, iterable, tap, observe } from 'streamlets'

pipe(
  iterable([1, 2, 3, 4]),
  tap(console.log),
  observe
)

// --> Nothing happens
```

<br>

> 💡 `observeLater()` will NOT start the stream immediately after being greeted. Instead, you can invoke its `.start()` method at your
> own pace

<br>

## Observation