Similar to [custom sources and sinks](./custom-sources-&-sinks), you can create your own custom transforms. Similar to [`source()`](./source) or [`sink()`](./sink) utilities, you can use [`transform()`](./transform) utility to conveniently build transforms:

```ts
// multiply.js
import { transform, source, sink } from 'streamlets'

// this is a transform that multiplies incoming values by given number.
export const multiply = transform((src, n) => {
  return source(snk => {

    // here we connect an intermediary sink
    // to the og source, so that we can intercept incoming values,
    // multiply them, and then feed them to the og sink.
    src.connect(sink({
      receive: t => snk.receive(n * t)
    }, snk))
  })
})
```
Which can then be used like this:
```ts
import { pipe, interval, tap, observe } from 'streamlets'
import { multiply } from './multiply.js'

pipe(
  interval(1000),
  multiply(2),
  tap(console.log),
  observe
)

// > 0
// > 2
// > 4
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-multiply-2ldcz?file=/src/multiply.js)

</div>

👉 We could have written `multiply()` in a much simpler manner as well:

```ts
import { transform, map } from 'streamlets'

export const multiply = transform((src, n) => map(src, t => t * n))
```

<br>


> 💡 [`transform()`](./transform) basically auto-curries your transform function, so that it can be used both in pipelines and
> as a simple function. In the above example, we can use `multiply()` in multiple ways:
> ```ts
> multiply(src, 2)        // --> normal way
> pipe(src, multiply(2))  // --> curried version
> multiply(2)(src)        // --> curried version
> ```

<br>

## Example: Buffering

For a more involved example, let's create a `buffer()` transform. It will simply collects incoming values until they reach
a given count, and then emits the buffered collection:

```ts
// buffer.js
import { transform, source, sink } from 'streamlets'

export const buffer = transform((src, n) => {
  return source(snk => {

    // the source might or might not be shared
    // between different sinks. to be safe, we should
    // create a separate buffer per sink.
    const buffer = []

    src.connect(sink({
      receive: t => {
        
        // push values into the buffer
        buffer.push(t)

        // if the buffer is filled up, then
        // emit it and clean it up.
        if (buffer.length >= n) {

          // emitting the buffer might result in data
          // being pulled from the stream synchronously,
          // which will result in more values being added
          // to the buffer right before its cleaned up.
          //
          // to avoid data loss in these situations, we must
          // copy the buffer first, clean it up, and emit the
          // copy, which won't be affected by synchronous pulls.
          const copy = buffer.slice(0)
          buffer.length = 0
          snk.receive(copy)
        }
      }
    }, snk))
  })
})
```

<details><summary>Usage Code</summary>

```ts
import { pipe, interval, tap, observe } from 'streamlets'
import { buffer } from './buffer.js'

pipe(
  interval(250),
  buffer(10),
  tap(console.log),
  observe
)

// > [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
// > [10, 11, 12, 13, 14, 15, 16, 17, 18, 19]
// ...
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-buffer-4irxi?file=/src/buffer.js)

</div>

> 💡 The notation `sink({ ... }, snk)` used in previous two examples means the created sink will simply extend the behavior of `snk`.

<br>

We can similarly create a buffer transform that will buffer values based on passage of time, e.g. it will buffer values for one second and then flush the buffer, emitting it downstream:

```ts
export const bufferTime = transform((src, time) => {
  return source(snk => {
    const buffer = []
    let timeout

    src.connect(sink({
      receive: t => {
        buffer.push(t)

        // instead of counting buffer length, set a timer
        // to flush the buffer.
        if (!timeout) {
          timeout = setTimeout(() => {
            timeout = undefined
            const copy = buffer.slice(0)
            buffer.length = 0
            snk.receive(copy)
          }, time)
        }
      }
    }, snk))
  })
})
```

<br>

Instead of _waiting_ a specific number of milliseconds, we can also _wait_ for the next emission from a given stream, or resolution of a `Promise`. We can even change the amount we _wait_ based on the value that triggers the _wait_. This is how transforms such as [`debounce()`](./debounce) and [`throttle()`](./throttle) operate: they support not only milliseconds (simply a number), but also promises, streams, and functions that return a number, promise or stream based on given value.

To enable that kind of flexibility for our `bufferTime()` transform, we can simply use the [`wait()`](./wait) utility of `streamlets` package itself:

```ts
// buffer-time.js
import { source, sink, transform, wait, resolveWait } from 'streamlets'

export const bufferTime = transform((src, time) => {
  return source(snk => {
    const buffer = []
    let waiting

    src.connect(sink({
      receive: t => {
        buffer.push(t)

        if (!waiting) {

          // instead of `setTimeout()`, we use `wait()`.
          waiting = wait(
            () => {
              waiting = undefined
              const copy = buffer.slice(0)
              buffer.length = 0
              snk.receive(copy)
            },

            // this determines the "amount" we need to wait
            // based on triggering value `t`.
            resolveWait(time, t)
          )
        }
      }
    }, snk))
  })
})
```

<details><summary>Usage Code</summary>

```ts
import { pipe, interval, tap, observe } from 'streamlets'
import { bufferTime } from './buffer-time.js'

pipe(
  interval(250),
  // increase the buffering time linearly
  bufferTime(x => interval(x * 250)),
  tap(console.log),
  observe
)
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-buffer-4irxi?file=/src/buffer-time.js)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./flow-control)

---

</div>

<br><br>