Here is a quick overview of utility functions provided by `streamlets` package:

<br>

### [`pipe()`](./pipe)
Pipes given values to each other. Hopefully will be deprecated if/when [the pipeline operator](https://github.com/tc39/proposal-pipeline-operator) lands.
```ts
pipe(a, b, c) === c(b(a))
```
```ts
pipe(
  interval(1000),
  tap(console.log),
  observe
)

// is the same as

observe(tap(interval(1000), console.log))
```
<br>

### [`connect()`](./connect)
Connects a source and a sink. Can be used to connect custom sinks in pipelines.
```ts
pipe(
  src,
  // ...
  connect(myCustomSink)
)
```
<br>

### [`first()`](./first)
Returns a promise that resolves with the first value the source emits (from now).
```ts
await first(src)
```
<br>

### [`last()`](./last)
Returns a promise that resolves with the last value the source emits (before ending the stream).
```ts
await last(src)
```
<br>

### [`nth()`](./nth)
Returns a promise that resolves with the nth value the source emits (from now).
```ts
await nth(src, 2)
```
```ts
await pipe(src, nth(2))
```
<br>

### [`next()`](./next)
Returns an [async iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncIterator) for
looping over emissions of the source using [`for await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).
```ts
for await (const i of next(src)) {
  // ...
}
```
<br>

### [`source()`](./source)
Creates a custom source using the given greeting function.
```ts
const hellowWorldSrc = source(sink => {
  sink.greet(talkback({
    start() {
      sink.receive('Hellow World!')
      sink.end()
    }
  })
})
```
<br>

### [`sink()`](./sink)
Creates a custom sink.
```ts
const pull@ = () => {
  let count = 0
  let talkback

  return sink({
    greet: (talkback = t).start(),
    receive: () => (++count === 2) ? talkback.stop() : talkback.request()
  })
}
```
<br>

### [`talkback()`](./talkback)
Creates a custom talkback, useful for creating custom sources.
```ts
const randomSrc = source(sink => {
  sink.greet(talkback({
    request: () => sink.receive(Math.random())
  })
})
```
<br>

### [`transform()`](./transform)
Creates a custom transform. Mainly auto-curries transform functions.
```ts
// _mul is not pipeable
const _mul = (src, n) => map(src, x => x * n)

// mul is pipeable
const mul = transform(_mul)
```
<br>

### [`wait()`](./wait)
Its like `setTimeout()`, but also accepts promises (will invoke the callback when the promise resolves) and sources (will invoke the callback when the source emits).
```ts
// says hi in a second
wait(() => console.log('HALO'), 1000)

// says hi when `asyncTask()` is done
wait(() => console.log('HALO'), asyncTask())

// says hi when `source` emits its next value
wait(() => console.log('HALO'), source)
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Protocol](https://github.com/loreanvictor/streamlet/blob/main/docs/protocol.md)

---

</div>

<br><br>