Typically sources are not shared. For example, [`interval()`](./interval) creates a new timer per observation:

```ts
const src = tap(interval(1000), console.log)

const obs1 = observe(src)
const obs2 = observe(src)

// > 0
// > 0
// > 1
// > 1
// ...
```

If we pause `obs1`, the timers will get out of sync:

```ts
setTimeout(() => obs1.stop(), 3000)
setTimeout(() => obs1.start(), 5000)

// >‌ 0
// > 0
// > 1
// > 1
// ---> here, obs1 is paused, obs2 continues
// > 2
// > 3
// ---> obs1 returns, but it is counting from 2 (and it logs after obs2 now)
// > 4
// > 2   ---> this is obs1 lagging behind
// > 5
// > 3   ---> this is obs1 lagging behind
// ...
```

<br>

The [`share()`](./share) transform will share a source amongst all observations:

```ts
import { share, interval, observe, tap } from 'streamlets'

const src = tap(interval(1000), console.log)
const shared = share(src)

const obs1 = observe(shared)
const obs2 = observe(shared)

// 👉 we will have one log now,
// because the tapped source is shared
// between observations!

// > 0
// > 1
// > 2
// ...
```

<br>

> 🚀 [`share()`](./share) can be used as an optimization tool: if you have heavy computation in your stream, sharing it
> ensures that those computations will be executed only once per data point from source.

<br>

If we now pause an observation on a shared interval, the paused observation will simply miss out on some
data while the timer keeps going on:

```ts
import { pipe, interval, tap, share, observe } from 'streamlets'

const shared = pipe(interval(1000), share)

const obs1 = pipe(
  shared,
  tap((x) => console.log('A: ' + x)),
  observe
)

const obs2 = pipe(
  shared,
  tap((x) => console.log('B: ' + x)),
  observe
)

setTimeout(() => obs1.stop(), 3000)
setTimeout(() => obs1.start(), 5000)

// > A: 0
// > B: 0
// > A: 1
// > B: 1
// ---> A is paused here
// > B: 2
// > B: 3
// ---> A returns from this point on
// > B: 4
// > A: 4    // ---> A has just skipped over 2 & 3
// > B: 5
// > A: 5
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-share-mniu8?file=/src/index.js)

</div>

> ℹ️ [`share()`](./share) will connect to the original source only once, and will _multicast_ all incoming data amongst its own sinks.
> When it has no sinks (all sinks stop observing it), it will also stop the connection to the original source.
>
> This means that for example, if all observations of a shared timer pause, the shared timer itself will pause too.

<br>

## Subjects

A [`Subject`](./subject) is a shared source which is also a sink, i.e. you can feed values to it manually:
```ts
import { Subject, pipe, tap, observe } from 'streamlets'

const sub = new Subject()
pipe(
  sub,
  tap(console.log),
  observe
)

sub.receive(1)
// > 1

sub.receive(42)
// > 42
```

<br>

Or you can connect it to another source via [`connect()`](./connect) utility:

```ts
import { pipe, Subject, interval, tap, map, connect, observe } from 'streamlets'

const subject = new Subject()

pipe(
  interval(1000),
  map(x => x * 2),
  tap(console.log),

  // connect subject to the source so it reads its values
  connect(subject)
)

pipe(
  // subject also acts as a source, emitting all values
  // it receives to its observers
  subject,

  tap(x => console.log('Also: ' + x)),
  observe
)

subject.receive('Before timer')

// > Also: Before timer
// > 0
// > Also: 0
// > 2
// > Also: 2
// ...
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-subject-zkqix?file=/src/index.js)

</div>

Using the [`replay()`](./replay) transform, you can also read the last emitted value of a subject (or any other source for that matter) synchronously:
```ts
import { replay, Subject, observe } from 'streamlets'

const subject = replay(new Subject())

// IMPORTANT:
// if you do not observe the subject, then
// the values won't be tracked as well.
observe(subject)

subject.receive(42)

console.log(subject.last)
// > 42
```

<br>

> 💡 [`replay()`](./replay) transform will also emit the latest value to new observers.

<br><br>

<div align="center">

---

[📖 READ NEXT: Custom Sources & Sinks](https://github.com/loreanvictor/streamlet/wiki/custom-sources-&-sinks)

---

</div>