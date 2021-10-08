<div align="center">

<img src="https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/logo-cutout.svg" width="128px"/>
  
# Streamlets

</div>

Streamlets are utilities for handling pullable, listenable, sync and async streams of data and event. For example, imagine you want to log elements of an array waiting one second between each log. Without streamlets, it would look like this:

```ts
const log = arr => {
  let cursor = 0
  const interval = setInterval(() => {
    if (cursor >= arr.length) {
      clearInterval(interval)
    } else {
      console.log(arr[cursor++])
    }
  })
}
```

With streamlets, it looks like this:

```ts
import { pipe, iterable, pullrate, tap, iterate } from 'streamlets'

const log = arr => pipe(
  iterable(arr),
  pullrate(1000),
  tap(console.log),
  iterate
)
```
As a bonus, you would be able to pause / resume this stream as well:
```ts
const iteration = log([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

setTimeout(() => iteration.stop(), 3000)
setTimeout(() => iteration.start(), 5000)
```