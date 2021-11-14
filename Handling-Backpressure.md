A source can produce data faster than the sink can consume it. For example, here the sink (the body of the for loop)
takes longer to process each data:

```ts
// the source produces data every 500ms
const src = interval(500)

// the sink takes 1s to process each data point
for await (const i of next(src)) {
  console.log(i)
  await sleep(1000)
}
```

<br>

In these situations, we need to manage this excess flow by applying backpressure. For example, [`next()`](./next) by default
handles backpressure by being _lossy_, i.e. it drops values emitted before the sink has processed previous values:

```ts
const src = interval(500)
for await (const i of next(src)) {
  console.log(i)
  await sleep(1000)
}

// > 0
// > 3
// > 5
// ...
```

<br>

## Shared and non-shared sources

A non-shared source produces data specific for each sink, which means in theory they are able to slow down to match the needs
of the sink. Specifically, the source can be _paused_ whenever it overwhelms the sink, and then _resumed_ when the sink is able
to accept more data (given that the source supports _pausing_ and _resuming_).

This is what [`backpress()`](./backpress) transform does. It pauses the source whenever it pushes data before
the sink has requested any:

```ts
// apply back pressure to the interval
const src = backpress(interval(500))

for await (const i of next(src)) {
  console.log(i)
  await sleep(1000)
}

// > 0
// > 1
// > 2
// > 3
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-lossy-next-k48cs?file=/src/index.js)

</div>

This strategy does not work for shared sources. A shared source is already producing the same data for other sinks, and _pausing_
its stream for a sink simply means the sink missing out on some data (imagine pausing a live sports match, you'll simply miss out the duration of the pause).

<br>

## Lossy Backpressure

To stop the sink from being overwhelmed, one solution is to drop excess data points. For example, [`next()`](./next) drops all values
until the sink is free again. Similarly, [`backpress()`](./backpress) will _miss_ values pushed by shared sources while it has them on
pause (again, because the sink hasn't yet requested more data).

There are lots of use cases for lossy backpressure: for example when the user is typing into a text input and you want to auto-fetch
data based on their query, you can simply [`debounce()`](./debounce) the input stream and drop its values until
its rate drops below a certain threshold (i.e. the user has stopped typing):

<details>
<summary>HTML Code</summary>

```html
<button>Click Me Rapidly!</button>
<div></div>
```

</details>

```ts
import { pipe, event, debounce, observe, tap } from 'streamlets'

const button = document.querySelector('button')
const div = document.querySelector('div')

pipe(
  event(button, 'click'),
  tap(() => div.textContent = 'Clicking ...'),

  // the stream doesn't get passed here as long as the button
  // is clicked faster than once per 500ms
  debounce(500),

  tap(() => div.textContent = 'Tired of clicking?'),
  observe
)
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-debounce-5rmd1?file=/script.js)

</div>

Alternatively, you can [`throttle()`](./throttle) the stream, allowing data at maximum specified rate and dropping
values in between:

<details>
<summary>HTML Code</summary>

```html
<button>Click Me Rapidly!</button>
<div></div>
```

</details>

```ts
import { pipe, event, observe, tap, scan } from 'streamlets'

const button = document.querySelector('button')
const div = document.querySelector('div')

pipe(
  event(button, 'click'),

  // no matter how fast you click on the button,
  // the counter won't increase faster than once per second.
  throttle(1000),

  scan(c => c + 1, 0),
  tap(c => div.textContent = c),
  observe
)
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-throttle-sci4t?file=/script.js)

</div>

## Lossless Backpressure

As mentioned above, for non-shared sources you can apply lossless backpressure using [`backpress()`](./backpress) transform.
For shared sources, the only lossless solution is to [`buffer()`](./buffer) the excess data so that the sink can consume them
at its own pace:

```ts
// buffer excess values from src
// which can be pulled by the sink at its own pace
const src = buffer(interval(500))

for await (const i of next(src)) {
  console.log(i)
  await sleep(1000)
}

// > 0
// > 1
// > 2
// > 3
// ...
```
<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-lossy-next-k48cs?file=/src/index.js)

</div>

The downside of this approach is that if the source is consistently producing data faster than what the sink can consume,
then the buffer will get larger and larger, consuming ever increasing amounts of memory. You could put a limit
on the buffer (i.e. `buffer(src, 128)`, but then you would start losing data when the buffer overflows, and you would
be back to a lossy solution.

<br><br>

<div align="center">

---

[📖 READ NEXT: Custom Sources & Sinks](./custom-sources-&-sinks)

---

</div>

<br><br>