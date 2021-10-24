```ts
function merge<T>(...sources: Source<T>[]): Source<T>
```
```
          a:  ------1------2-----3--|
          b:  -x-------y------z--------w-|
merge(a, b):  -x----1--y---2--z--3-----w-|
```

<br>

Merges given sources together, emitting everything that each one emits. For example, in the code below, input from given
`<input/>` will be displayed on the `<div/>`, but it gets interrupted with messages from the timer:

<details><summary>HTML Code</summary>

```html
<input type="text" placeholder="Type something ..." />
<div></div>
```

</details>

```ts
import { pipe, event, interval, filter,
  merge, observe, tap, map } from 'streamlets'

const $input = document.querySelector('input')
const $div = document.querySelector('div')

// create a timer that reminds you
// of elapsed time every 3 seconds
const timer = pipe(
  interval(1000),
  filter((x) => x % 3 === 0),
  map((x) => `${x} seconds have passed!`)
)

// get the input value
const input = pipe(
  event($input, 'input'),
  map(() => $input.value)
)

// merge the two streams
pipe(
  merge(timer, input),
  tap((x) => ($div.textContent = x)),
  observe
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-merge-rkhn5?file=/script.js)

</div>

> 💡 If one of the sources ends due to an error, the whole stream will be closed. If a source ends without an error,
> the merged stream will continue until all sources end their corresponding substreams.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>