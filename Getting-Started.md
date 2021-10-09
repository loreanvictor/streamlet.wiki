The most simple data stream is a source that is being observed (or iterated on):

```ts
import { interval, observe } from 'streamlets'

// this source emits every second
const src = interval(1000)

// lets observe the source
observe(src)     
```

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

// > 1
// > 2
// > 3
// ...
```

`observe()` returns an `Observation`, which can be stopped and restarted at will:

```ts
const src = interval(1000)
const tapped = tap(src, x => console.log(x))
const obs = observe(tapped)

setTimeout(() => obs.stop(), 3000)
setTimeout(() => obs.start(), 5000)

// > 1
// > 2
// > 3
// --> here we get a pause for 2 seconds
// > 4
// > 5
// ...
```

> 👉 Streams typically hold latch onto some resources while they are being observed.
> For example, `interval()`s will keep an interval running while they are being observed.
> You **MUST** always stop the observation to clean up these resources.