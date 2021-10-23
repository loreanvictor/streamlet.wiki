```ts
interface Sink<T> {
  greet(talkback: Talkback)
  receive(value: T)
  end(reason?: unknown)
}
```
```ts
interface Talkback {
  start()
  request()
  stop(reason?: unknown)
}
```

<br>

Sinks are consumers of data and events. Some sinks might wait for the [source](./sources) to push data (which means they best suite _listenable_ sources), while others might pull data at every turn (which means they best suite _pullable_ sources). Here is a quick overview of sink factories and sinkage transforms in `streamlets` package:

<br>

### [`observe()`](./observe)
Creates an [`Observation`](./observe#observation) and connects it to given source. An `Observation` is a sink that waits
for the source to push.
```ts
// receives values each second and logs them
pipe(
  interval(1000),
  tap(console.log),
  observe
)
```
<br>

### [`iterate()`](./iterate)
Creates an [`Iteration`](./iterate#iteration) and connects it to given source. An `Iteration` requests a value initially and
after each new value received.
```ts
// pulls values from given iterable and logs them
pipe(
  iterable([1, 2, 3]),
  tap(console.log),
  iterate
)
```
<br>

### [`notify()`](./notify)
Creates a [`Notification`](./notify#notification) and connects it to given source. A `Notification` requests data on init and
ends after the first data point received.
```ts
// gets one value from source and logs it
pipe(
  iterable([1, 2, 3]),
  tap(console.log)
  notify
)

// > 1
```
<br>

### [`tap()`](./tap)
Taps into given source, handling incoming data with given function:
```ts
// logs all data pushed by source
pipe(
  source,
  tap(x => console.log(x)),
  observe
)
```
<br>

### [`finalize()`](./finalize)
Handles ending of the stream (which might be due to an error):
```ts
// logs if there is an error
pipe(
  source,
  finalize(err => err && console.log('ERROR!')),
  observe
)
```
<br>

### [`greet()`](./greet)
Run callback when the stream is started:
```ts
// when the stream starts, greets the outside world
pipe(
  source,
  greet(() => console.log('Hellow There!')),
  observe
)
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Transforms](./transforms)

---

</div>

<br><br>