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

## Example: Collecting

For a more involved example, let's create a `collect()` transform. It will simply collect incoming values until they reach
a given count, and then emits the collection:

```ts
// collect.js
import { transform, source, sink } from 'streamlets'

export const collect = transform((src, n) => {
  return source(snk => {

    // the source might or might not be shared
    // between different sinks. to be safe, we should
    // create a separate collection per sink.
    const collection = []

    src.connect(sink({
      receive: t => {
        
        // push values into the collection
        collection.push(t)

        // if the collection is filled up, then
        // emit it and clean it up.
        if (collection.length >= n) {

          // emitting the collection might result in data
          // being pulled from the stream synchronously,
          // which will result in more values being added
          // to the collection right before its cleaned up.
          //
          // to avoid data loss in these situations, we must
          // copy the collection first, clean it up, and emit the
          // copy, which won't be affected by synchronous pulls.
          const copy = collection.slice(0)
          collection.length = 0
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
import { collect } from './collect.js'

pipe(
  interval(250),
  collect(10),
  tap(console.log),
  observe
)

// > [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
// > [10, 11, 12, 13, 14, 15, 16, 17, 18, 19]
// ...
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-collect-4irxi?file=/src/collect.js)

</div>

> 💡 The notation `sink({ ... }, snk)` used in previous two examples means the created sink will simply extend the behavior of `snk`.

<br>

We can similarly create a collect transform that will collect values until certain time is elapsed:

```ts
// collect-time.js
export const collectTime = transform((src, time) => {
  return source(snk => {
    const collection = []
    let timeout

    src.connect(sink({
      receive: t => {
        collection.push(t)

        // instead of counting collection length, set a timer
        // to emit the collection.
        if (!timeout) {
          timeout = setTimeout(() => {
            timeout = undefined
            const copy = collection.slice(0)
            collection.length = 0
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

To enable that kind of flexibility for our `collectTime()` transform, we can simply use the [`wait()`](./wait) utility of `streamlets` package itself:

```ts
// collect-time.js
import { source, sink, transform, wait, resolveWait } from 'streamlets'

export const collectTime = transform((src, time) => {
  return source(snk => {
    const collection = []
    let waiting

    src.connect(sink({
      receive: t => {
        collection.push(t)

        if (!waiting) {

          // instead of `setTimeout()`, we use `wait()`.
          waiting = wait(
            () => {
              waiting = undefined
              const copy = collection.slice(0)
              collection.length = 0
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
import { collectTime } from './collect-time.js'

pipe(
  interval(250),
  // increase the time we collect stuff linearly
  collectTime(x => interval(x * 250)),
  tap(console.log),
  observe
)
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-collect-4irxi?file=/src/collect-time.js)

</div>

<br>

`streamlets` package only includes the building blocks and commonly used utilities and transforms, to keep
the library small and laser-focused. For more specialized use-cases, you are encouraged to build custom transforms
of your own (or use third-party libraries that do so). Here are some more examples of such custom transforms:

- [`sample()`](./custom-transform-example:-sample)

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>