In this example, we want to create an alternative to [`flatten()`](./flatten) that maintains a connection to all inner sources (until they end), instead of maintaining only one connection. It is a an equivalent to RxJS's [`mergeAll()`](https://rxjs.dev/api/operators/mergeAll) operator, and combined with [`map()`](./map) would behave like RxJS's [`mergeMap()`](https://rxjs.dev/api/operators/mergeMap).

```
              a:  --1---2----3------4---5----6----7-8-|
              b:  ----x---y-----z----|
              c:  ---@---*--------$-------#-----$---@----&-|
          outer:  -a---b---c----------------------|
mergeAll(outer):  --1---2-y--3--z-$-4---5-#---6-$-|
```

<br>

To get started, we can outline our transform:

```ts
export const mergeAll = src => {
  // TODO
}
```

<br>

> 💡 Note that we don't need to use [`transform()`](./transform) utility here, since our transform only
> takes one argument and doesn't need currying.

<br>

As with the case of [`collect()`](./custom-transform-collect) transform, we will use an intermediate sink and source between
the original sink and source of the stream to add the modified behavior:

```ts
import { source, sink } from 'streamlets'

export const mergeAll = src => source(snk => {
  src.connect(sink({

    greet(tb) {
      // this will be called when the outer source wants to initialize
      // the process and provide the sink a talkback
    },

    receive(inner) {
      // this will be called with newly emitted inner sources
    },

    end(reason) {
      // this will be called when the outer source ends
      // the stream, potentially due to some error.
    }
  })
})
```

<br>

The simplest way of flattening all inner sources into one is to just pass the talkback provided by the outer source
directly to the sink:

```ts
    greet(tb) {
      snk.greet(tb)
    },
```
And connect a _proxy_ sink to every inner source, routing the incoming values to the actual sink:

```ts
    receive(inner) {
      inner.connect(sink({
        greet(tb) {
          tb.start()
        },

        receive(t) {
          snk.receive(t)
        },

        end(reason) {
          // TODO: handle errors / end of stream
        }
      })
    }
```

Which, put together, gives us the baseline merge all transform:

```ts
import { source, sink } from 'streamlets'


export const mergeAll = src => source(snk => {
  src.connect(sink({
    greet(tb) {
      snk.greet(tb)
    },

    receive(inner) {
      inner.connect(sink({
        greet(tb) {
          tb.start()
        },

        receive(t) {
          snk.receive(t)
        },

        end(reason) {
          // TODO
        }
      })
    },

    end(reason) {
      // TODO
    }
  })
})
```

<br>

☝️ This bare-bones version would work with _listenable_ sources properly, however it lacks any error-handling as it stands. What should be done when an inner source errors? What should be done when the outer source ends but some inner sources are still going?

<br>