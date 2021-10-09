Often times you find yourself in need of controlling rate and flow of data / event streams. You don't want to spam your APIs, for example, or you might want to wait for the user to finish typing before querying their input, etc.

You can control the flow from either side: you can for example control the rate at which data is pushed from a source, or you can control the rate at which sinks connect to a source or pull data. `streamlets` package comes with transforms suitable for both kind of control.

<br>

## Pull Rate & Connect Rate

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

It can be combined with `fetch()` (which creates sources from network requests) and `iterate()` to poll an endpoint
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

<br>

In this example, if XKCD is down, `fetch()` will emit an error and the stream will end. If we want to retry to see when XKCD will be back up, we can use the `retry()` transform:

```ts
import { pipe, fetch, pullrate, tap, finalize, iterate, retry } from 'streamlets'

pipe(
  fetch('http://xkcd.com/info.0.json'),
  pullrate(5000),
  tap(() => console.log('XKCD is online!')),
  finalize(() => console.log('XKCD is offline!')),

  // when there is an error, retry instead of giving up!
  retry,

  iterate
)
```

<br>

`retry()` operator will reconnect the sink to the source whenever the source ends the stream due to an error. The issue with this example is that when XKCD is down, `retry()` will reconnect rapidly, bypassing the `pullrate()` control and spamming the API. To avoid this, we can use `connectRate()` transform, which controls the rate at which sinks can connect to the source:

```ts
import {
  pipe, fetch, pullrate, connectRate,
  tap, finalize, iterate, retry
} from 'streamlets'

pipe(
  fetch('http://xkcd.com/info.0.json'),
  pullrate(5000),

  // we can only attempt reconnecting once every second
  connectRate(1000),

  tap(() => console.log('XKCD is online!')),
  finalize(() => console.log('XKCD is offline!')),
  retry,
  iterate
)
```

<br><br>

## Debouncing & Throttling

`debounce()` controls the rate at which how much data the source can push.

<br><br>