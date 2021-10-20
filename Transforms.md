Transforms create new sources from older ones, adding / altering some behavior. Here is a quick overview of transforms provided by `streamlets` package:

<br>

### [`map()`](./map)
Mapps every incoming value according to given mapping.
```ts
map(interval(1000), x => x * 2)
```
```ts
pipe(src, map(x => x * 2))
```
```
                 src:  ---1----2--3----4---|
map(src, x => x * 2):  ---2----4--6----8---|
```
<br>

### [`filter()`](./filter)
Filters incoming values, only allowing those who match given condition.
```ts
pipe(src, filter(x => x % 2 === 0))
```
```
                          src:  ---1--2----3--4---|
filter(src, x => x % 2 === 0):  ------2-------4---|
```
<br>

### [`take()`](./take)
Takes a maximum number of values from stream and then ends.
```ts
pipe(src, take(3))
```
```
         src:  ---1-2---3--4---5----|
take(src, 3):  ---1-2---3|
```
<br>

### [`append()`](./concat#append)
Appends given source to the original source, emitting its values after the original source is done.
```ts
// emits a, b, c, then emits every second.
pipe(
  of('a', 'b', 'c'),
  append(interval(1000))
)
```
```
           a:  ---1--2----3--|
           b:  -x---y---z--|
append(a, b):  ---1--2----3---x---y---z--|
```
<br>