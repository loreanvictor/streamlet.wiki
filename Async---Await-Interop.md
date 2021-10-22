You can use [`async`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)/[`await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await) to pull single values from sources, using [`first()`](./first) utility:

```ts
import { first, Subject } from 'streamlets'

// will log the first value coming from given source
// this is the first value emitted by the source
// AFTER `first()` is called.
//
const logFirst = async src => {
  const value = await first(src)
  console.log('GOT:' + value)
}

const sub = new Subject()
logFirst(sub)

// ...

sub.receive(42)
// > GOT: 42
```

<br>

Use [`last()`](./last) to get the last value emitted by the source (before it ends the stream):

```ts
import { last, pipe, interval, tap, take } from 'streamlets'

const run = async () => {
  const src = pipe(
    interval(1000),
    tap(console.log),
    take(4),
  )

  const val = await last(src)
  console.log('GOT: ' + val)
}

run()

// > 0
// > 1
// > 2
// > 3
// > GOT: 3
```

<br>

Use [`nth()`](./nth) to get the nth value emitted by the source:
```ts
import { nth, pipe, interval, tap, take } from 'streamlets'

const run = async () => {

  // you can also directly pipe sources to `first`, `last` and `nth`
  // and await the result.
  //
  const val = await pipe(
    interval(1000),
    tap(console.log),
    take(4),
    nth(3)
  )

  console.log('GOT: ' + val)
}

run()

// > 0
// > 1
// > 2
// > GOT: 2
```

<br>

## Async Iteration

You can also use [`for await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of) to iterate
on emissions of a source, using [`next()`](./next) utility:

```ts
import { next, interval } from 'streamlets'

const run = async () => {
  for await (const i of next(interval(1000))) {
    console.log(i)
  }
}

run()

// > 0
// > 1
// > 2
// ...
```

<br>

👉 Note that [`next()`](./next) is a _lossy_ generator: if the body of the loop takes longer to finish before
the next value arrives, the next value will be lost:

```ts
import sleep from 'sleep-promise'

// this is a log function that suspiciously
// takes some time to log stuff
//
const slowLog = async (i) => {
  console.log(i)
  await sleep(1000)
}
```
```ts
import { next, interval } from 'streamlets'

// our `interval` produces values faster than
// `slowLog` can consume them, so some values
// will be lost.
//
const lossy = async () => {
  for await (const i of next(interval(500))) {
    await slowLog(i)
  }
}

lossy()

// > 0
// > 3
// > 5
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-lossy-next-k48cs?file=/src/index.js)

</div>

You can use [`pullBuffer()`](./pull-buffer) transform to ensure no values are lost:
```ts
import { interval, pullBuffer, pipe, next } from 'streamlets'

// here we buffer all values coming from the source,
// waiting for the loop body to pull on them at its own pace.
//
const notLossy = async () => {
  const buffered = pipe(
    interval(500),
    pullBuffer,
    next
  )

  for await (const i of buffered) {
    await slowLog(i)
  }
}

notLossy()

// > 0
// > 1
// > 2
// > 3
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-lossy-next-k48cs?file=/src/index.js)

</div>

> ⚠️⚠️ **WARNING** ⚠️⚠️
>
> When your source is producing values faster than your loop body is consuming them,
> buffering the values will most probably result in an every growing buffer kept in memory.

<br><br>

<div align="center">

---

[📖 READ NEXT: Custom Sources & Sinks](./custom-sources-&-sinks)

---

</div>

<br><br>
