```ts
interface Source<T> {
  connect(sink: Sink<T>)
}
```

<br>

Sources are producers of data and events. Sources can be _listenable_, which means they would push values on their own, _pullable_, which means they wait for [sinks](./sinks) to request data before pushing, or a mixture of both. Here is a quick overview of source factories in `streamlets` package:

<br>

### [`of()`](./of)
Creates a listenable source that synchronously emits given values.
```ts
// emits 1, 2 & 3 synchronously
of(1, 2, 3)
```
<br>


### [`iterable()`](./iterable)
Creates a pullable source from given iterable (array, generator, iterator).
```ts
// emits 1, 2 & 3 when pulled
iterable([1, 2, 3])
```
<br>

### [`interval()`](./interval)
Creates a timer that emits increasing integers at given periods.
```ts
// emits every second
interval(1000)
```
<br>

### [`promise()`](./promise)
Turns a `Promise` into a source.
```ts
// emits when `asyncTask()` is done.
promise(asyncTask())
```
<br>

### [`event()`](./event)
Creates a stream from DOM events.
```ts
// emits when `btn` is clicked.
event(btn, 'click')
```
<br>

### [`fetch()`](./fetch)
Creates a stream from given http(s) request. Is listenable, but can be pulled to request again.
```ts
// emits results from `https://my.api`
fetch('https://my.api')
```
<br>

### [`Subject`](./subject)
A shared source that is also a sink and can be manually controlled.
```ts
new Subject()
```
<br>

### [`concat()`](./concat)
Concats streams (similar to concatenating arrays).
```ts
// emits 1, 2, 3 synchronously.
// then emits 4, 5, 6 when pulled.
// then emits 7, 8, 9, ... every second.
concat(
  of(1, 2, 3),
  iterable([4, 5, 6]),
  map(interval(1000), x => x + 7)
)
```
```
           a:  ---1--2--3--|
           b:  ---x--y--z--|
concat(a, b):  ---1--2--3-----x--y--z--|
```
<br>

### [`merge()`](./merge)
Merges given streams into one.
```ts
// emits every 2 seconds, OR when `btn` is clicked.
merge(
  interval(2000),
  event(btn, 'click')
)
```
```
          a:  ------1------2-----3--|
          b:  -x-------y------z--------w-|
merge(a, b):  -x----1--y---2--z--3-----w-|
```
<br>

### [`combine()`](./combine)
Combines given streams, emitting arrays of latest values of each.
```ts
// emits every 2 seconds AND when user inputs text into `input`,
// in the form of `[2, 'hellow']`
combine(
  interval(2000),
  map(
    event(input, 'input'),
    () => input.value
  )
)
```
```
            a:  ---1 ------2 -------3 --|
            b:  -x ---y -------z ----------w ---|
combine(a, b):  ---1x-1y---2y--2z---3z-----3w---|
```
<br>

### [`expr()`](./expr)
Creates expressions of sources.
```ts
const a = interval(1000)
const b = interval(500)

// when either a or b emit, emits the sum of their latest values.
expr($ => $(a) + $(b))
```
```
                     a:  -----1------2-----3-|
                     b:  -2-------0-----3------6--|
expr($ => $(a) + $(b)):  -----3---1--2--5--6---9--|
```

<br>

### [`memo()`](./memo)
Like [`expr()`](./expr), but only re-calculates when sources emit different values from last run, and only
emits when the result of the calculation is different from last run.

```
                     a:  -----4------6-----3-|
                     b:  -2-------2-----4------6--|
memo($ => $(a) % $(b)):  -----0---------2--3------|
```

> 💡 Use [`memo()`](./memo) instead of [`expr()`](./expr) when performing expensive calculations.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sinks](./sinks)

---

</div>

<br><br>