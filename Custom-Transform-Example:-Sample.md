In this example, we create a custom sampling transform, which _samples_ emissions from the original source
only when a second, _sampler_ source emits.

```
                 src:  --1----2--3----4-----5--6----|
             sampler:  --------X-X-------X---------------|
sample(src, sampler):  --------2-3-------4----------|
```
```ts
import { transform, distinct, combine, map, scan, pipe } from 'streamlets'
import { until } from './until'


export const sample = transform((src, sampler) => {
  // first lets index emissions of the sampler so we can uniquely identify them:
  //
  const index = scan(sampler, c => c + 1, 0)

  // now lets combine the source and the sampler index.
  // note that we want emissions from sampler index until source is alive,
  // not after that.
  //
  const combined = combine(src, until(index, src))

  // now lets filter out emissions without a unique sampler index
  //
  const sampled = distinct(combined, (a, b) => a[1] === b[1])

  // and map everything back to values from the original source
  //
  return map(sampled, ([x]) => x)
}, 2)
```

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