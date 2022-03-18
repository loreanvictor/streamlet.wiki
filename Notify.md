```ts
function notify<T>(source: Source<T>, handler: (t: T) => void): Notification<T>
function notify<T>(handler: (t: T) => void): (source: Source<T>) => Notification<T>
```

<br>

Creates a [`Notification`](#notification) and connects it to given source. It will start the stream when greeted, pull a single
value and executes the handler on the first value that comes from the upstream, disconnecting afterwards.

```ts
import { pipe, interval, notify } from 'streamlets'

pipe(
  interval(1000),
  notify(console.log)
)

// after one second ...
// > 0
```
```ts
import { iterable, notify } from 'streamlets'

notify(
  iterable(['A', 'B', 'C']),
  x => console.log(x.toLowerCase())
)

// > a
```
<br>

## Notification

A `Notification` is a sink that will request a value on greet, and end after receiving a single value. It also allows control over the stream (by exposing controls of its received talkback):

```ts
class Notification<T> implements Sink<T>, Talkback {
  constructor(private readonly handle: Handler<T>) {}

  // these methods allow the Notification to act as a sink
  greet(talkback: Talkback)
  receive(t: T)
  end() {}

  // these methods expose control over received talkback
  start()
  request()
  stop(reason?: unknown)
}
```

<br>

> ⚠️ Warning: Currently if you `stop()` a `Notification`, you cannot resume it later. This behavior might change in future.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sinks](./sinks)

---

</div>

<br><br>