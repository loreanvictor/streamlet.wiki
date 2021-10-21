```ts
class Subject<T>
  implements Source<T>, Sink<T>, Talkback
{ }
```

A shared source which is also a sink and a talkback, and can be used to send data to sinks _imperatively_.
