The same way we can have _arrays of arrays_, we can have _streams of streams_:

```ts
import { iterable } from 'streamlets'

const higherOrderStream = iterable([
  iterable([1, 2, 3]),
  iterable([4, 5, 6]),
  iterable([7, 8, 9]),
])
```

<br>

The [`flatten()`](./flatten) transform flattens higher order streams. It will connect to the outer stream and then connect to
the last emitted inner stream.

```ts
import { iterable, flatten, tap, iterate } from 'streamlets'

const higherOrderStream = iterable([
  iterable([1, 2, 3]),
  iterable([4, 5, 6]),
  iterable([7, 8, 9]),
])

pipe(
  higherOrderStream,
  flatten,
  tap(console.log),
  iterate
)

// > 1, 2, 3, 4, 5, 6, 7, 8, 9 
```

<br>

Similar to iterable sources, we can have higher order streams of listenable sources. For example, if we want a timer that is reset
by click of a button, we can map every click event to a new timer, creating a stream of timers:

<details>
<summary>HTML Code</summary>

```html
<button>Start / Reset the Timer!</button>
<div></div>
```

</details>

```ts
import { pipe, event, interval, map, flatten, observe, tap } from 'streamlets'

const button = document.querySelector('button')
const div = document.querySelector('div')

pipe(
  event(button, 'click'),

  // map every click to a new timer
  map(() => interval(100)),

  // flatten the stream
  flatten,

  tap((c) => (div.textContent = c / 10)),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-flatten-l7rsf?file=/script.js)

</div>

☝️ In this example, when a new timer is created, the old timer is stopped and discarded. [`flatten()`](./flatten) always _cancels_ (stops) the last
inner source before starting the next one emitted by the outer source.

<br>

## Mid-Flight Switching

The cancelling behavior of [`flatten()`](./flatten) comes in pretty handy when we are creating
API requests per user input, which is one of the most common use cases of higher-order streams. In the following example,
if the user changes the input while we've already made a request, the mid-flight request will be cancelled automatically
and a new request for the new input will be made:

<details>
<summary>HTML Code</summary>

```html
<h1>Poké-Search</h1>
<input type="text" />
<pre></pre>
```

</details>

```ts
const input = document.querySelector('input')
const pre = document.querySelector('pre')

pipe(
  // get user input
  event(input, 'input'),

  // wait until the user finishes typing
  debounce(500),

  // map the input to an API request (which is the inner stream)
  map((i) => fetch(`https://pokeapi.co/api/v2/pokemon/${i}`)),
  flatten,

  // extract the JSON body of incoming response.
  // this is another inner-stream since it is an async task
  map((r) => promise(r.json())),
  flatten,

  // display the received JSON
  map((v) => JSON.stringify(v, null, 2)),
  tap((v) => (pre.textContent = v)),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-demo-kv8ww?file=/script.js)

</div>

> 💡 [`promise()`](./promise) creates a source from a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

<br><br>

<div align="center">

---

[📖 READ NEXT: Shared Sources & Subjects](https://github.com/loreanvictor/streamlet/wiki/shared-sources-&-subjects)

---

</div>

<br><br>