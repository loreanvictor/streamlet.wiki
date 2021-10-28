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