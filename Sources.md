Sources are producers of data and events. Sources can be _listenable_, which means they would push values on their own, _pullable_, which means they wait for sinks to request data before pushing, or a mixture of both. Here is a quick overview of source factories in `streamlets` package:

- [`of()`](./of) \
  Creates a listenable source that synchronously emits given values:
  ```ts
  of(1, 2, 3)
  ```

- [`iterable()`](./iterable) \
  Creates a pullable source from given iterable (array, generator, iterator):
  ```ts
  iterable([1, 2, 3])
  ```