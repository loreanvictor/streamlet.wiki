```ts
function concat<T>(...sources: Source<T>[]): Source<T>
```
```
           a:  ---1--2--3--|
           b:  ---x--y--z--|
concat(a, b):  ---1--2--3-----x--y--z--|
```