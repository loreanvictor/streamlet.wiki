The most simple data stream is a source that is being observed (or iterated on):

```ts
import { interval, observe } from 'streamlets'

// this source emits every second
const src = interval(1000)

// lets observe the source
observe(src)     
```

<br>

This code does nothing in particular, since we just observe the source without doing anything with it.
To receive the data from a source, we can _tap_ into the stream:

```ts
import { interval, tap, observe } from 'streamlets'

const src = interval(1000)

// this still does nothing, as this tapped source
// is not observed yet.
const tapped = tap(src, x => console.log(x))

// now we'll have a log every second.
observe(tapped)

// > 0
// > 1
// > 2
// ...
```

<br>

`observe()` returns an `Observation`, which can be stopped and restarted at will:

```ts
const src = interval(1000)
const tapped = tap(src, x => console.log(x))
const obs = observe(tapped)

setTimeout(() => obs.stop(), 3000)
setTimeout(() => obs.start(), 5000)

// > 0
// > 1
// --> here we get a pause for 2 seconds
// > 2
// > 3
// ...
```

<br>

> 👉 **DON'T** forget to stop observations when you are done!
>
> Streams typically hold latch onto some resources while they are being observed.
> For example, `interval()`s will keep an interval running while they are being observed.
> If you do not call `.stop()` on the corresponding observation, the timer will keep running.

<br><br>

## Pullables and Listenables

In the example above, `interval()` returns a timer that will automatically push values every second. This is a _listenable_ source, which means it will _push_ data without being asked to.

Some sources might be _pullable_ instead, i.e. they might wait for someone _pulling_ data before sending it. For example, `iterable()` creates pullable sources from iterables (arrays, iterators, generators):

```ts
import { iterable, tap, observe } from 'streamlets'

const src = iterable([1, 2, 3, 4, 5])
const tapped = tap(src, x => console.log(x))

// this does nothing. the source needs to be pulled.
observe(src)
```

<br>

`observe()` will not pull on the source by its own, but you can request data via the returned `Observation`:
```ts
const src = iterable([1, 2, 3, 4, 5])
const tapped = tap(src, x => console.log(x))

const obs = observe(src)

obs.request()
// > 1

obs.request()
// > 2
```

<br>

Alternatively, you can use `iterate()`, which will pull the source on initialization and after receiving each data point:

```ts
import { iterable, tap, iterate } from 'streamlet'

const src = iterable([1, 2, 3, 4, 5])
const tapped = tap(src, x => console.log(x))

iterate(tapped)
// > 1, 2, 3, 4, 5
```

<br>

> 💡 `iterate()` returns an `Iteration` which can be stopped and restarted similar to an `Observation`.

<br><br>

## Transformations

In most cases, you'd need to _transform_ the data coming from the source in some way: you might want to filter some irrelevant data points, or might want to change every incoming value according to some mapping.

```ts
import { interval, observe, tap, map, filter } from 'streamlet'

const src = interval(1000)

// only allow even values
const filtered = filter(src, x => x % 2 === 0)

// multiply every incoming value by 10
const mapped = map(filtered, x => x * 10)

const tapped = tap(mapped, console.log)
observe(tapped)

// > 0
// > 20
// > 40
// > 60
// ...
```

<br>

To make these transformation chains shorter and more readable, you can use the `pipe()` utility:

```ts
import { interval, observe, tap, map, filter, pipe } from 'streamlet'

pipe(
  interval(1000),
  filter(x => x % 2 === 0),
  map(x => x * 10),
  tap(console.log),
  observe
)

// > 0
// > 20
// > 40
// > 60
// ...
```

<br>

The `pullrate()` transform controls the rate at which the source can be pulled:

```ts
pipe(
  iterable([1, 2, 3, 4, 5]),
  pullrate(1000),
  tap(console.log),
  iterate
)

// the values will be logged with one second delay between each.
// > 1
// > 2
// > 3
// ...
```

<br>

Which can be combined with `fetch()` (which creates sources from network requests) and `iterate()` to poll an endpoint
with given rate. For example, this code checks if XKCD is alive every 5 seconds:

```ts
import { pipe, fetch, pullrate, tap, finalize, iterate } from 'streamlets'

pipe(
  fetch('http://xkcd.com/info.0.json'),
  pullrate(5000),
  tap(() => console.log('XKCD is online!')),
  finalize(() => console.log('XKCD is offline!')),
  iterate
)
```
[▶️ Play around on Sandbox](https://codesandbox.io/s/streamlets-xkcd-healtheck-7vpjp?file=/src/index.js)

<br>

> 💡`finalize()` is like `tap()`, but it will only execute when the source has ended the stream (possibly due to an error).

<br><br>