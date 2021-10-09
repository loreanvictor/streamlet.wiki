You can simply install the `streamlets` package:

```bash
npm i streamlets
```

<br>

Or you can import it via a URL (thanks to [Skypack](https://www.skypack.dev)):

```html
<script type="module">
  import { pipe, interval, tap, observe } from 'https://cdn.skypack.dev/streamlets'

  // ...
</script>
```

<br>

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