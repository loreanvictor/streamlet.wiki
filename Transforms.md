Transforms create new sources from older ones, adding / altering some behavior. Here is a quick overview of transforms provided by `streamlets` package:

<br>

### [`map()`](./map)
Maps every incoming value according to given mapping.
```ts
map(interval(1000), x => x * 2)
```
```ts
pipe(src, map(x => x * 2))
```
```
                 src:  ---1----2--3----4---|
map(src, x => x * 2):  ---2----4--6----8---|
```
<br>

### [`filter()`](./filter)
Filters incoming values, only allowing those who match given condition.
```ts
pipe(src, filter(x => x % 2 === 0))
```
```
                          src:  ---1--2----3--4---|
filter(src, x => x % 2 === 0):  ------2-------4---|
```
<br>

### [`take()`](./take)
Takes a maximum number of values from stream and then ends.
```ts
pipe(src, take(3))
```
```
         src:  ---1-2---3--4---5----|
take(src, 3):  ---1-2---3|
```
<br>

### [`until()`](./until)
Keeps the stream open until given source ends.
```ts
pipe(src, until(gate))
```
```
             src:  ---1-----2-3---4-5-6-----7-8---|
            gate:  --x--y----z----w-----|
until(src, gate):  ---1-----2-3---4-5-6-|
```

<br>

### [`append()`](./append)
Appends given source to the original source, emitting its values after the original source is done.
```ts
// emits a, b, c, then emits every second.
pipe(
  of('a', 'b', 'c'),
  append(interval(1000))
)
```
```
           a:  ---1--2----3--|
           b:  -x---y---z--|
append(a, b):  ---1--2----3---x---y---z--|
```
<br>

### [`prepend()`](./prepend)
Prepends given source to the original source, emitting its values before the original source is done.
```ts
// emits 0, 1, 2 with a second delay, then emits a, b, c
pipe(
  of('a', 'b', 'c'),
  prepend(take(interval(1000), 3))
)
```
```
            a:  ---1--2----3--|
            b:  -x---y---z--|
prepend(a, b):  -x---y---z-----1--2----3--|
```
<br>

### [`distinct()`](./distinct)
Only allows values that differ from last emitted.
```ts
distinct(src)
```
```ts
pipe(src, distinct)
```
```
          src:  ---1-1--2--1--3--3-2--|
distinct(src):  ---1----2--1--3----2--|
```
<br>

### [`scan()`](./scan)
Accumulates incoming values using given function, emitting the accumulated result at each step.
```ts
// emits 1, 3, 6
pipe(
  of(1, 2, 3),
  scan((t, x) => t + x),
  tap(console.log),
  observe
)
```
```
                       src:  --1---2-3---|
scan(src, (t, x) => t + x):  --1---3-6---|
```
<br>

### [`flatten()`](./flatten)
Flattens a higher-order stream, connecting to the last emitted inner source.
```ts
// starts a new interval (with longer delays) when `src` emits
pipe(
  src,
  map(x => interval(x * 2),
  flatten,
)
```
```
           a:  ---1--2----3----4--|
           b:  -x---y---z---|
           c:  --*----@-------!-|
         src:  ---a----b---c--------|
flatten(src):  ---1--2---x---*----@-|
```
<br>

### [`share()`](./share)
Shares a source between all sinks.
```ts
pipe(src, share)
```
```ts
share(src)
```
<br>

### [`replay()`](./replay)
Replays the last emitted value to new sinks. Also provides a `.last` property that allows reading last emitted value synchronously.
```ts
pipe(src, replay)
```
```ts
const replayed = replay(src)

// ...

console.log(replayed.last)
```

<br>

### [`retry()`](./retry)
Reconnects to the source whenever an error happens on the stream.
```ts
// when the query fails (for example, NOT FOUND), will reconnect to the source
// instead of ending the stream.
pipe(
  event(input, 'input'),
  map(() => fetch(`https://my.api?q=${input.value}`)),
  flatten,
  finalize(() => console.log('QUERY FAILED!'),
  retry,
  observe
)
```
```ts
retry(src, 3) // 👉 reconnect only 3 times on failure
```
<br>

### [`debounce()`](./debounce)
Only allows emissions which are not followed by another emission in specified timespan.
```ts
pipe(
  event(input, 'input'),
  debounce(200),  // 👉 wait until user finishes typing (200ms after last input)
  // ...
)
```
```
pipe(
  src,
  debounce(x => interval(x * 100)),  // 👉 dynamic timespan
  // ...
)
```
```
             src:  --1-2---3-4-5----6---7-8-|
debounce(src, 2):  -------2-------5----6----|
```
<br>

### [`throttle()`](./throttle)
Blocks the stream after emitting a value for given time span.
```ts
pipe(
  event(btn, 'click'),
  throttle(1000),  // 👉 pick up a click event at most once per second
  // ...
)
```
```ts
pipe(
  src,
  throttle(x => interval(x * 100)), // 👉 dynamic timespan
  // ...
)
```
```
             src:  --1-2---3-4-5----6---7-8-|
throttle(src, 2):  --1-----3--------6---7---|
```
<br>

### [`pullrate()`](./pullrate)
Limits the rate at which a source can be pulled.
```ts
// logs values with 1 second delay between each.
pipe(
  iterable([1, 2, 3, 4]),
  pullrate(1000),
  tap(console.log),
  iterate
)
```
<br>

### [`connectRate()`](./connect-rate)
Limits the rate at which sinks can connect to the source.
```ts
// retries the endpoint every 1 second when it is down.
pipe(
  fetch('https://my.api/endpoint'),
  pullrate(3000),    // 👉 polls the endpoint every 3 seconds
  connectRate(1000), // 👉 reconnects every 1 second on failure
  // ...
  iterate
)
```
<br>

### [`stream()`](./stream)
Pulls values on a _pullable_ source (on init and after every emission), and pushes them downstream.
```ts
pipe(src, stream)
```
```
stream(src)
```
> 💡Turns a _pullable_ source to a _listenable_ source.
<br>

### [`buffer()`](./buffer)
Buffers values that are pushed by the source, and emits them on request (pull).
```ts
pipe(src, buffer)
```
```ts
pipe(src, buffer(3)) // 👉 buffer only last 3 values
```
> 💡Turns a _listenable_ source to a _pullable_ source.

<br>

### [`backpress()`](./backpress)
Stops the source if it pushes values without the sink having requested any.
```ts
backpress(src)
```
> 💡Helps managing backpressure.

<br>

### [`pullAfter()`](./pull-after)
Pulls more data from the source after given task is done.
```ts
pipe(
  iterableSource,
  pullAfter(async data => { ... }),
  // ...
  observe
)
```

<br>

### [`batch()`](./batch)
Batches emissions of given source to emit maximum once per event loop pass.
```ts
const src = new Subject()

pipe(
  batch(src),
  tap(console.log),
  observe
)

src.receive(40)
src.receive(41)
src.receive(42) // only 42 will be logged
```
> 💡Useful for handling expensive side effects or combined sources of synchronously dependent streams.

<br><br>

<div align="center">

---

[📖 READ NEXT: Utilities](./utilities)

---

</div>

<br><br>