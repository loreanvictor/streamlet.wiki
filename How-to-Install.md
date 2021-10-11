Install the `streamlets` package (via [NPM](https://www.npmjs.com/package/streamlets) or [yarn](https://yarnpkg.com/package/streamlets)):

```bash
npm i streamlets
```

<br>

On [Deno](https://deno.land) or on modern browsers,
you can also directly import it from [Skypack](https://www.skypack.dev):

```ts
// deno
import { pipe, interval, tap, observe } from 'https://cdn.skypack.dev/streamlets'

// ...
```
```html
// browser
<script type="module">
  import { pipe, interval, tap, observe } from 'https://cdn.skypack.dev/streamlets'

  // ...
</script>
```

<br>

## Environment

Some utilities depend on [`AbortController`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController). It is already implemented in [most modern browsers](https://caniuse.com/?search=AbortController) and in Node v15 upwards. If you are 

<br>

## Alternative Methods
Or, you can get it via a CDN:

```html
<script src="https://unpkg.com/streamlets@0.1.0/dist/bundles/streamlet.es6.min.js"></script>
<script>
  const {
    interval, pipe, tap, startWith, observe,
  } = streamlet

  // ...
</script>
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Getting Started](https://github.com/loreanvictor/streamlet/wiki/getting-started)

---

</div>

<br><br>