Sources and sinks are the core concepts of streamlets. Sources produce data, sinks consume that data, and transforms create new sources by extending / modifying the behavior of existing sources. Schematically, any stream looks like this:

```ts
const src = ...
const modifiedSrc = transform(src, ...)
const sink = ...

modifiedSrc.connect(sink) // --> the sink starts listening to the source
```
Or equivalently:
```ts
pipe(
  src,
  transform(...),
  connect(sink)
)
```

<br>

Any object can act as a source or a sink, as long as it implements the corresponding interfaces and responds according to the [streamlet protocol](https://github.com/loreanvictor/streamlet/blob/main/docs/protocol.md):
```ts
interface Source<T> {
  connect(sink: Sink<T>)
}
```
```ts
interface Sink<T> {
  greet(talkback: Talkback)
  receive(data: T)
  end(reason?: unknown)
}
```

<br><br>

<div align="center">

---

[📖 READ NEXT: Shared Sources & Subjects](https://github.com/loreanvictor/streamlet/wiki/shared-sources-&-subjects)

---

</div>