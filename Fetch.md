```
function fetch(url: string | Request, options?: RequestInit): Source<Response>
```

<br>

Sends a request to given URL, and emits the response. Accepts same options as [native `fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

```ts
import { fetch, pipe, promise, flatten, map, tap, observe } from 'streamlets'

pipe(
  fetch('https://my.api'),
  map(res => promise(res.json()),
  flatten,
  tap(console.log),
  observe
)
```

<br>

> 💡 Calls [native `fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) under the hood, and if it fails (for example
> response status is not 200), will end the stream with the given error.

<br>

`fetch()` sends the request and pushes the response when connected to. It can also be pulled, which will cause it to send the request again. This behavior can be used to poll APIs (combine it with [`pullrate()`](./pullrate) to avoid spamming the API):

```ts
import { pipe, fetch, pullrate, tap, finalize, iterate } from 'streamlets'

// checks every 5s if XKCD is online,
// ends the stream when it goes offline.
pipe(
  fetch('http://xkcd.com/info.0.json'),
  pullrate(5000),
  tap(() => console.log('XKCD is online!')),
  finalize(() => console.log('XKCD is OFFLINE!!!')),
  iterate
)
```

<div align="right">

[![Try in Sandbox](https://raw.githubusercontent.com/loreanvictor/streamlet/main/misc/wiki-playground-btn.svg)](https://codesandbox.io/s/streamlets-xkcd-healtheck-7vpjp?file=/src/index.js)

</div>

> 💡 Will ignore pulls when there is a mid-flight request.

<br>

`fetch()` automatically uses an [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) to cancel mid-flight requests when it is stopped. Combined with _cancelling_ behavior of [`flatten()`](./flatten), you can avoid stale requests
when new information (such as user input) arrives:

<details><summary>HTML Code</summary>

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

<br>

> 👉 `fetch()` depends on the native `fetch()`, which is not present in some environments (such as Node). It also requires `AbortController`. [Read this](./how-to-install#environment) for more info and workarounds.

<br><br>

<div align="center">

---

[📖 READ NEXT: Sources](./sources)

---

</div>

<br><br>