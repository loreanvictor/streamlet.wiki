```ts
function interval(period: number): Source<number>
```

<br>

Emits increasing values at given intervals.

```ts
import { interval, pipe, tap, observe } from 'streamlets'

pipe(
  interval(1000),
  tap(console.log),
  observe
)

// --> values logged one at a time each second
// > 0
// > 1
// > 2
// ...
```

<br>

Intervals can be paused / resumed:

<details><summary>Sink Code</summary>

```ts
import { sink } from 'streamlets'

// this is a custom sink that pauses the stream for 3 seconds
// after it receives first two values.
export const pauser = () => {
  let count = 0
  let talkback

  return sink({
    greet: t => (talkback = t).start(),
    receive: () => {
      if (++count === 2) {
        talkback.stop()
        setTimeout(() => talkback.start(), 3000)
      }
    }
  })
}
```

</details>

```ts
import { interval, pipe, connect, tap } from 'streamlets'
import { pauser } from './pauser.js'

pipe(
  interval(1000),
  tap(console.log),
  connect(pauser())
)

// > 0
// > 1
// ---> 3 seconds pause here
// > 2
// > 3
// ...
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-interval-sveb4?file=/src/index.js)

</div>

> 💡 Pausing and resuming intervals is NOT precise: if you pause an interval of 1s at 2.5s, after resuming it
> it will start again at 2s mark.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>