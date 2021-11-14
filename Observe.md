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

An `Observation` is effectively a sink that also allows direct control over the stream (by exposing
controls of its received talkback):

```ts
class Observation<T> implements Sink<T>, Talkback {

  // these methods allow an observation to act as a sink
  greet(talkback)
  receive(data)
  end(reason)

  // these methods expose control over received talkback
  start()
  request()
  stop(reason)
}
```

<br>

You can pause / resume the stream by calling `.start()` and `.stop()` methods:

```ts
const observation = pipe(
  src,
  tap(...),
  observe
)

observation.stop() // --> pauses the stream
observation.start() // --> resumes the stream
```

<br>

As noted above, an `Observation` DOES NOT pull values on its own. You can however use its `.request()` method
to manually pull values:

```ts
import { iterable, tap, observe, pipe } from 'streamlets'


const observation = pipe(
  iterable([1, 2, 3, 4]),
  tap(console.log),
  observe
)

observation.request()
// > 1

observation.request()
// > 2
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Sinks](./sinks)

---

</div>

<br><br>