# RXLine

```
npm i rxline
```

## Basics

The primary objects in **RXLine** are _lines_ and _transforms_.
- A _transform_ represents sync/async transformations on objects.
  - so sync functions, e.g. `x => x * 2`
  - or async functions, e.g. `async x => { await something(); return x * 3; }`
  - or functions returning `Observable`s, e.g. `x => of(x * 2).pipe(delay(250))`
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
```