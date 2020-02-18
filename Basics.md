Typical usage of **RXLine** looks like this:

1. You define a _line_, i.e. a list/stream of objects (called its _content_),
2. You define some (sync or async) transformations on the objects of the _line_ (called its _transform_),
3. You request the line to be processed, i.e. its transformations to be applied on its _content_.

```typescript
import { line, sequentially } from 'rxline';

line([1, 2, 3, 4])         // --> define the line
  .pipe(x => x * 2)        // --> add a transform
  .pipe(x => x + 11)       // --> expand the transform
  .collect(console.log);   // --> process and collect the results.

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

## Peeking Line's Content during Transform:

```typescript
line([1, 2, 3, 4])
  .peek(console.log)
  .pipe(x => x * 2)
  .peek(console.log)
  .collect(console.log);

// Result:
// 1, 2, 2, 4, 3, 6, 4, 8
// [2, 4, 6, 8]
```

## Processing Line's Content

### `.collect()`

The _line_'s _transform_ will be applied to its _content_ and the result, gathered in an array, passed to given callback:

```typescript
line([1, 2, 3, 4])
  .pipe(x => x * 10)
  .drop(x => x > 35)
  .collect(r => console.log(r.length));

// Result:
// 3
```

The method with which the _transform_ is applied to the _line_'s _content_ is called a _processing strategy_. **RXLine** comes with two simple processing strategies: `sequentially` (one by one) and `concurrently` (all at once, in parallel). By default, the `.collect()` uses `sequentially`, but you can provide it the _processing strategy_ you need:

```typescript
import { line, concurrently, sequentially } from 'rxline';

line([1, 2, 3, 4])
  .pipe(x => new Promise(resolve => setTimeout(() => resolve(x * 3), 100 - (10 * x))))
  .collect(sequentially, console.log);

// Result:
// [3, 6, 9, 12]

line([1, 2, 3, 4])
  .pipe(x => new Promise(resolve => setTimeout(() => resolve(x * 3), 100 - (10 * x))))
  .collect(concurrently, console.log);

// Result:
// [12, 9, 6, 3]
```
### `.process()`

Similar to `.collect()`, but instead of collecting the results in an array, will return a new _line_ who's _content_ is the processed content of the original _line_:

```typescript
const l1 = line([1, 2, 3, 4]).pipe(x => x * 2);
l1.content$.subscribe(console.log);
// 1, 2, 3, 4

const l2 = l1.process();
l2.content$.subscribe(console.log);
// 2, 4, 6, 8
```

Similar to `.collect()`, you can provide a _processing strategy_ to `.process()`. By default it will use `sequentially`.

```typescript
line([1, 2, 3, 4])
  .pipe(x => new Promise(resolve => setTimeout(() => resolve(x * 3), 100 - (10 * x))))
  .peek(console.log)
  .process(concurrently);

// Result:
// 12, 9, 6, 3
```