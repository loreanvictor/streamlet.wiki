Install the `streamlets` package (via [NPM](https://www.npmjs.com/package/streamlets) or [yarn](https://yarnpkg.com/package/streamlets)):

```bash
npm i streamlets
```

<br>

On modern browsers or [Deno](https://deno.land),
you can directly import it from [Skypack](https://www.skypack.dev):

```html
<!-- browser -->
<script type="module">
  import { pipe, interval, tap, observe } from 'https://cdn.skypack.dev/streamlets'

  // ...
</script>
```
```ts
// deno
import { pipe, interval, tap, observe } from 'https://cdn.skypack.dev/streamlets'

// ...
```

> 👉 **IMPORTANT**
>
> For use in production, always use a [pinned URL](https://docs.skypack.dev/skypack-cdn/api-reference/pinned-urls-optimized).
> You can generate one by opening [this link](https://cdn.skypack.dev/streamlets).

<br>

## Environment

Some utilities depend on [`AbortController`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController). It is already implemented in [most modern browsers](https://caniuse.com/?search=AbortController), in Deno and in Node 15.0.0 upwards. For older environments, you can use [this polyfill](https://www.npmjs.com/package/yet-another-abortcontroller-polyfill). If your Node version is under 14.5.0, you also would need [a polyfill for `EventTarget`](https://www.npmjs.com/package/event-target-polyfill):

```bash
npm i event-target-polyfill yet-another-abortcontroller-polyfill
```
```js
import 'event-target-polyfill'
import 'yet-another-abortcontroller-polyfill'

// ...
```

Additionally, `fetch()` utility relies on the [native `fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), which is absent from Node. You can use [`isomorphic-fetch`](https://www.npmjs.com/package/isomorphic-fetch) to bridge that gap:

```bash
npm i isomorphic-fetch
```
```js
import 'isomorphic-fetch'

// ...
```

<br>

## Ancient Browsers
You can also get the bundle from a CDN like [UNPKG](https://unpkg.com), though this method is only recommended for browsers not supporting [JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) (which are [pretty rare](https://caniuse.com/?search=modules)):

```html
<script src="https://unpkg.com/streamlets@0.1.0/dist/bundles/streamlet.es6.min.js"></script>
<script>
  const {
    interval, pipe, tap, startWith, observe,
  } = streamlet

  // ...
</script>
```

In such an environment, you will also need all of [these polyfills](#environment).

<br><br>

<div align="center">

---

[📖 READ NEXT: Getting Started](https://github.com/loreanvictor/streamlet/wiki/getting-started)

---

</div>

<br><br>