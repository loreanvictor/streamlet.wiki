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

`streamlets` package only includes the building blocks and commonly used utilities and transforms, to keep
the library small and laser-focused. For more specialized use-cases, you are encouraged to build custom transforms
of your own (or use third-party libraries that do so). Here are some more examples of such custom transforms:

- [`sample()`](./custom-transform:-sample)
- [`collect()`](./custom-transform:-collect)
- [`mergeAll()`](./custom-transform:-merge-all)

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>