```ts
class Subject<T>
  implements Source<T>, Sink<T>, Talkback
{ }
```

<br>

A shared source which is also a sink and a talkback, and can be used to send data to sinks _imperatively_.

```ts
import { Subject, pipe, tap, observe } from 'streamlets'

const subject = new Subject()

pipe(
  subject,
  tap(console.log),
  observe
)

subject.receive(42)
// > 42
```

<br>

Call `.end()` to end the stream:
```ts
import { Subject, pipe, tap, finalize, observe } from 'streamlets'

pipe(
  subject,
  tap(console.log),
  finalize(() => console.log('THE END')),
  observe
)

subject.receive(42)
// > 42

subject.receive(43)
// > 43

subject.end()
// > THE END
```
<br>

Pass a _reason_ (e.g. an error) to `.end()` to signal that the stream has ended due to an error:
```ts
import { Subject, pipe, tap, finalize, observe } from 'streamlets'

pipe(
  subject,
  tap(console.log),
  finalize(err => {
    if (err) {
      console.log('SOMETHING WENT WRONG::')
      console.log(err)
    } else {
      console.log('THE END!')
    }
  }),
  observe
)

// ...

subject.end('You shall not pass')
// > SOMETHING WENT WRONG::
// > You shall not pass
```

<br>

## Multicasting

A `Subject` can have multiple observers, and will _multicast_ the same data to all of them (it is a shared source):
```ts
import { Subject, pipe, tap, observe } from 'streamlets'

const subject = new Subject()

const A = pipe(
  subject,
  tap(x => console.log('A:: ' + x)),
  observe
)

subject.receive(42)
// > A:: 42

// 👉 Now lets add another observer
const B = pipe(
  subject,
  tap(x => console.log('B:: ' + x)),
  observe
)

// 👉 Values will be received by both observers
subject.receive(43)
// > A:: 43
// > B:: 43

// 👉 If we stop one observer, it won't receive the values
A.stop()
subject.receive(44)
// > B:: 44

// 👉 But if we start it again, it will resume receiving values
A.start()
subject.receive(45)
// > A:: 45
// > B:: 45
```

<br>

> 💡 A `Subject` that is ended (i.e. `.end()` is called on it) won't accept any more observers.

<br>

## Using Subjects as Sinks

`Subject`s can also behave like a sink, where they can observe another source. You can connect them to a source
using [`connect()`](./connect) utility.

```ts
import { Subject, interval, pipe, connect, tap, map, observe } from 'streamlets'
import sleep from 'sleep-promise'

// create a subject
const subject = new Subject()

// add one observer
pipe(
  subject,
  tap(x => console.log('A:: ' + x)),
  observe,
)

// add another observer
pipe(
  subject,
  tap(x => console.log('B:: ' + x)),
  observe,
)

// connect the subject to another source
pipe(
  interval(1000),
  map(x => x * 2),
  connect(subject)
)

// let's pause the thing after 3 seconds ...
await sleep(3000)
subject.receive('PAUSING ...')
subject.stop()

// and resume it after 2s
await sleep(2000)
subject.receive('RESUMING ...')
subject.start()

// > A:: 0
// > B:: 0
// > A:: 2
// > B:: 2
// > A:: PAUSING ...
// > B:: PAUSING ...
// > A:: RESUMING ...
// > B:: RESUMING ...
// > A:: 4
// > B:: 4
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-subject-xqvw9?file=/src/index.mjs)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>