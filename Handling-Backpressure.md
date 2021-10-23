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

This is what [`backpress()`](./backpress) transform does exactly. It pauses the source whenever it pushes data before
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

