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
```ts
import { pipe, fetch, pullrate, tap, finalize, iterate } from 'streamlets'


// checks every 5 seconds to see if xkcd.com is alive

pipe(
  fetch('http://xkcd.com/info.0.json'),
  pullrate(5000),
  tap(() => console.log('XKCD is online!')),
  finalize(() => console.log('XKCD is offline!')),
  iterate
)
```

<br>

> 💡 `iterateLater()` will NOT start the stream immediately after being greeted. Instead, you can invoke its .start() method 
> at your own pace.

<br>

## Iteration

An `Iteration` is a sink that also allows direct control over the stream (by exposing
controls of its received talkback):

```ts
class Iteration<T> implements Sink<T>, Talkback {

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
const iteration = pipe(
  iterable([1, 2, 3, 4]),
  pullrate(1000),
  tap(console.log),
  iterate
)

setTimeout(() => iteration.stop(), 3000)
setTimeout(() => iteration.start(), 5000)


// > 1
// > 2
// -----> pause for 3 seconds
// > 3
// > 4
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-pausing-iteration-nhdbt)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Sinks](./sinks)

---

</div>

<br><br>