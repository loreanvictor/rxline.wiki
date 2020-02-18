The primary objects in **RXLine** are _lines_ and _transforms_.
- A _transform_ represents sync/async transformations on objects.
  - so sync functions, e.g. `x => x * 2`
  - or async functions, e.g. `async x => { await something(); return x * 3; }`
- A _line_ represents a collection of objects (called its _content_) and a _transform_ that is to be applied on those objects.
  - The _content_ of a _line_ can be an array, a promised array, or even an `Observable`.
  - The _line_'s _transform_ is not applied to its content until requested.

The typical way of using **RXLine** is basically defining a _line_, describing its _transform_, and then applying the _transform_ on the _line_'s _content_ using some _processing strategy_, e.g. sequentially (process each item in the line, then process the next one) or concurrently (process items in the line in parallel):

```typescript
import { line, sequentially } from 'rxline';

line([1, 2, 3, 4])                       // --> define the line
  .pipe(x => x * 2)                      // --> add a transform
  .pipe(x => x + 11)                     // --> expand the transform
  .collect(sequentially, console.log);   // --> process and collect the results.

// Result:
// [13, 15, 17, 19]
```

## Creating a Line

```typescript
import { line } from 'rxline';

line([1, 2, 3, 4]);                  // --> a line from an array
```
```typescript
async function whatever() { 
  await stuff(); 
  return someArray;
}

line(whatever());                    // --> a line from a promised array
```
```typescript
import { interval } from 'rxjs';
import { take } from 'rxjs/operators';

line(interval(1000).pipe(take(23))); // --> a line from an `Observable`
```

When creating a _line_ from an observable, the observable is not immediately subscribed to. Instead, it will be subscribed to when the line is about to apply its transform on its content.

You can access the content of a line via its `.content$` property, which returns an `Observable`:

```typescript
line([1, 2, 3, 4]).content$.subscribe(console.log);

// Result:
// 1, 2, 3, 4
```

## Transforming Line's Content

```typescript
line([1, 2, 3, 4]).pipe(x => x * 2);
```

This will yield a new _line_ who has the same _content_ but a different _transform_. Incoming _transforms_ are combined with previous ones, so you can chain `.pipe()` multiple times:

```typescript
line([1, 2, 3, 4])    // --> transform is x => x
  .pipe(x => x * 2)   // --> transform is x => x * 2
  .pipe(x => x + 3);  // --> transform is x => (x * 2) + 3
```

You can also use `.pipe()` method to add asynchronous _transforms_:

```typescript
line([1, 2, 3, 4])
  .pipe(async x => {
    await something();
    return x * 3;
  });
```

You can use `.collect()` method to apply the final _transform_ and collect the results as an array (more on `.collect()`'s details later):

```typescript
line([1, 2, 3, 4])
  .pipe(x => x * 2)
  .pipe(x => x + 3)
  .collect(console.log);

// Result:
// [5, 7, 9, 11]
```

## Filtering Line's Content

```typescript
line([1, 2, 3, 4])
  .pick(x => x % 2 == 1)   // --> only pick odd numbers
  .pipe(x => x * 2)
  .collect(console.log);

// Result:
// [2, 6]
```

```typescript
line([1, 2, 3, 4])
  .drop(x => x % 2 == 1)   // --> drop odd numbers
  .pipe(x => x * 2)
  .collect(console.log);

// Result:
// [4, 8]
```

Similar to `.pipe()`, you can provide async functions to `.pick()` or `.drop()`:

```typescript
line(...).pick(async x => {
  await stuff();
  return x % 2 == 1;
});
```