In this example, we want to create a custom sampling transform, which _samples_ emissions from the original source
only when a second, _sampler_ source emits.

```
                 src:  --1----2--3----4-----5--6----|
             sampler:  --------X-X-------X---------------|
sample(src, sampler):  --------2-3-------4----------|
```

<br>

As a first step, we can write down the rough template for our transform:

```ts
import { transform } from 'streamlets'

export const sample = transform((src, sampler) => {
  // TODO
}, 2)
```

<br>

> ☝️ Note the second argument passed to [`transform()`](./transform):
> ```ts
> transform((src, sampler) => { ... }, 2)
> ```
> [`transform()`](./transform) basically auto-curries
> our function so that it becomes usable with [`pipe()`](./pipe), and the `2` indicates that it requires a minimum
> of 2 arguments, so it should curry the function when only 1 is supplied.

<br>

Now for sampling, we basically need to emit whenever `sampler` emits, with last value of `src`. To that end, we
can use [`combine()`](./combine) to first combine the two:

```ts
const combined = combine(src, sampler)
```

<br>

Unfortunately, `combined` will emit every time that `src` emits too. We can fix this by only allowing
values with a distinct emission from `sampler`, using the [`distinct()`](./distinct) transform:

```ts
const combined = combine(src, sampler)
const sampled = distinct(combined, (a, b) => a[1] === b[1])
```

<br>

> ☝️ The second argument given to [`distinct()`](./distinct) is a custom equality check it uses
> to identify distinct values.

<br>

Another issue is that distinct emissions from `sampler` might have the same value (since we don't know
what kind of a source it will be), which would cause them to not be emitted. We can also circumvent this
by _indexing_ the values coming from `sampler` using the [`scan()`](./scan) transform, and using that index
instead:

```ts
const index = scan(sampler, c => c + 1, 0)
const combined = combine(src, index)
const sampled = distinct(combined, (a, b) => a[1] === b[1])
```

<br>

We also only want to sample values _until_ `src` is still alive and has not ended the stream.
To that end, we can use the [`until()`](./until) transform to only receive values from `index` as long as `src` is
still alive:

```ts
const index = scan(sampler, c => c + 1, 0)
const combined = combine(src, until(index, src))
const sampled = distinct(combined, (a, b) => a[1] === b[1])
```

<br>

And as a final touch: `sampled` emits arrays in the form of `[value, index]`, which we would need
to map to `value` only:

```ts
const index = scan(sampler, c => c + 1, 0)
const combined = combine(src, until(index, src))
const sampled = distinct(combined, (a, b) => a[1] === b[1])

return map(sampled, ([x]) => x)
```

<br>

Now let's bring it all together:

```ts
import { transform, distinct, until, combine, map, scan, pipe } from 'streamlets'


export const sample = transform((src, sampler) => {
  const index = scan(sampler, c => c + 1, 0)
  const combined = combine(src, until(index, src))
  const sampled = distinct(combined, (a, b) => a[1] === b[1])

  return map(sampled, ([x]) => x)
}, 2)
```

<details><summary>Usage Code</summary>

```html
<button>Sample</button>
<div>
  <span id="timer"></span>
  :::
  <span id="sample"></span>
</div>
```
```ts
import { pipe, interval, event, observe,
  tap, map, take, finalize } from 'streamlets'

import { sample } from './sample'

const $btn = document.querySelector('button')
const $timer = document.querySelector('#timer')
const $sample = document.querySelector('#sample')

const timer = take(
  map(interval(100), x => (x / 10).toFixed(2)),
  100
)
const click = event($btn, 'click')

pipe(
  timer,
  tap(x => $timer.textContent = x),
  observe
)

pipe(
  timer,
  sample(click),
  tap(x => $sample.textContent = x),
  finalize(() => $timer.textContent = 'DONE'),
  observe
)
```

</details>

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-sample-prfee?file=/sample.js)

</div>

<br><br>

<div align="center">

---

[📖 READ NEXT: Custom Transforms](./custom-transforms)

---

</div>

<br><br>