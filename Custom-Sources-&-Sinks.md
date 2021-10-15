Sources and sinks are the core concepts of streamlets. Sources produce data, sinks consume that data, and transforms create new sources by extending / modifying the behavior of existing sources. Schematically, any stream looks like this:

```ts
const src = ...
const modifiedSrc = transform(src, ...)
const sink = ...

modifiedSrc.connect(sink) // --> the sink starts listening to the source
```
Or equivalently:
```ts
pipe(
  src,
  transform(...),
  connect(sink)
)
```

<br>

Any object can act as a source or a sink, as long as it implements the corresponding interfaces and responds according to the [streamlet protocol](https://github.com/loreanvictor/streamlet/blob/main/docs/protocol.md):
```ts
interface Source<T> {
  //
  // 1️⃣ this is called at the start of the process (by outside code).
  // the next step is for the source to "greet" this sink.
  //
  connect(sink: Sink<T>)
}
```
```ts
interface Sink<T> {
  //
  // 2️⃣ after connecting, the source greets the sink and provides a talkback.
  // the next step is for the sink to "start" the stream via this talkback.
  //
  greet(talkback: Talkback)

  //
  // 4️⃣ the source can send data to the sink after the stream has been
  // started by the sink in step (3).
  //
  receive(data: T)

  //
  // 5️⃣ the source might signal the end of the stream, and can
  // even provide a reason (for example, an error has occured).
  //
  end(reason?: unknown)
}
```
The `Talkback` passed to the sink (via `.greet()`) provides a method for the sink to _talk back_ to the source. It can be used to start or stop the stream of data or to request more data. Similar to sinks and sources, it can be any object implementing this interface:
```ts
interface Talkback {
  //
  // 3️⃣ after being greeted with a talkback, the sink starts
  // the stream using the talkback. the source may now send data,
  // the sink may now also request more data.
  //
  start()

  //
  // 4️⃣ the sink can request (pull) more data from the source
  // after it has started the stream in step (3).
  //
  request()

  //
  // 5️⃣ the sink can ask the source to stop sending more data.
  // it can also provide a reason for this (i.e. error).
  // the sink can "restart" the stream by calling `.start()` again.
  //
  stop(reason?: unknown)
}
```

<br>

## Example: A Random Source

The `streamlets` package provides [`source()`](./source) and [`talkback()`](./talkback) utilities to assist with creating custom sources. For example, this is a source that will respond with a random number when ever it is requested:

```ts
// random.js
import { source, talkback } from 'streamlets'

export const random = source(sink => {
  sink.greet(talkback({
    request() {
      sink.receive(Math.random())
    }
  }))
})
```

Which can then be used like any other (pullable) source:

```ts
import { pipe, tap, iterate, pullrate } from 'streamlets'
import { random } from './random.js'

pipe(
  random,
  pullrate(1000),
  tap(console.log),
  iterate
)

// Will log a random number every second.
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-random-source-u4h7u?file=/src/random.js)

</div>

## Example: Sink Announcer Source 

In this example, we create a custom source that announces what a sink does to all other sinks:

```ts
// sink-announcer.js
import { source, talkback } from 'streamlets'

export const sinkAnnouncer = () => {
  const connected = []
  const active = []

  const announce = (msg, originator) => {
    active.forEach((sink) => {
      if (sink !== originator) sink.receive(msg)
    })
  }

  return source((sink) => {
    const index = connected.length
    announce(`Sink #${index} connected.`)
    connected.push(sink)

    sink.greet(
      talkback({
        start() {
          announce(`Sink #${index} started.`)
          active.push(sink)
        },

        request() {
          announce(`Sink #${index} requested data.`, sink)
        },

        stop() {
          active.splice(active.indexOf(sink), 1)
          announce(`Sink #${index} stopped.`)
        }
      })
    )
  })
}
```

<details><summary>Usage Code</summary>

```ts
import { pipe, tap, observe } from 'streamlets'
import { sinkAnnouncer } from './sink-announcer.js'

const src = sinkAnnouncer()

pipe(src, tap(console.log), observe)

const o1 = pipe(
  src,
  tap((x) => console.log(`[1] ${x}`)),
  observe
)

// > Sink #1 connected.
// > Sink #1 started.

const o2 = pipe(
  src,
  tap((x) => console.log(`[2] ${x}`)),
  observe
)

// > Sink #2 connected.
// > [1] Sink #2 connected.
// > Sink #2 started.
// > [1] Sink #2 started.

o1.stop()

// > Sink #1 stopped.
// > [2] Sink #1 stopped.

o1.start()

// > Sink #1 started.
// > [2] Sink #1 started.

o2.request()

// > Sink #2 requested data.
// > [1] Sink #2 requested data.
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-sink-announcer-kdjcc?file=/src/sink-announcer.js)

</div>

### Example: Pauser Sink

In this example, we create a custom sink that pauses the source for given duration after every N values it receives.
Similar to [`source()`](./source) and [`talkback()`](./talkback), the [`sink()`](./sink) utility can be used for creating custom sinks:

```ts
// pauser-sink.js
import { sink } from 'streamlets'

export const pauserSink = (N, pause) => {
  let talkback
  let count = 0

  return sink({
    greet(tb) {
      talkback = tb
      talkback.start()
    },

    receive() {
      count++
      if (count >= N) {
        count = 0
        talkback.stop()
        setTimeout(() => talkback.start(), pause)
      }
    }
  })
}
```

<details><summary>Usage Code</summary>

```ts
import { pipe, interval, tap, connect } from 'streamlets'
import { pauserSink } from './pauser-sink.js'

pipe(
  interval(100),
  tap(console.log),
  connect(pauserSink(3, 1000))  // --> pause for a second after each 3 values
)

// > 0
// > 1
// > 2
// ---> pause here
// > 3
// > 4
// > 5
// ---> pause here
// ...
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-pauser-sink-3bom0?file=/src/pauser-sink.js)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Custom Transforms](https://github.com/loreanvictor/streamlet/wiki/custom-transforms)

---

</div>