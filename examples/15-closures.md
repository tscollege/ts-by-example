# Closures

A function can capture variables from the scope where it was created and keep using them after that scope has finished. This is a closure. TypeScript types the captured variables like any others, so closures are a natural way to keep private state.

```ts
// `count` lives in the scope of `makeCounter`. The returned
// functions close over it. Nothing else can read or change it.
function makeCounter(start = 0) {
  let count = start;
  return {
    next: () => ++count,
    reset: () => {
      count = start;
    },
  };
}

const a = makeCounter();
a.next();
a.next();
console.log(a.next());

// Every call creates a new, independent scope.
const b = makeCounter(100);
console.log(b.next());
console.log(a.next());
a.reset();
console.log(a.next());

// A closure that remembers its configuration.
function makeAdder(amount: number): (n: number) => number {
  return (n) => n + amount;
}
const addFive = makeAdder(5);
console.log(addFive(1), addFive(10));

// Closures are how memoization works. The cache is private to the
// returned function. The generic parameters `A` and `R` mean this works
// for any function that takes a string or number.
function memoize<A extends string | number, R>(fn: (arg: A) => R): (arg: A) => R {
  const cache = new Map<A, R>();
  return (arg) => {
    if (cache.has(arg)) {
      console.log("  cache hit for", arg);
      return cache.get(arg) as R;
    }
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

const slowSquare = (n: number) => n * n;
const fastSquare = memoize(slowSquare);
console.log(fastSquare(9));
console.log(fastSquare(9));

// A closure that allows a function to run once.
function once<T>(fn: () => T): () => T {
  let called = false;
  let result: T;
  return () => {
    if (!called) {
      called = true;
      result = fn();
    }
    return result;
  };
}
const init = once(() => {
  console.log("initializing");
  return 42;
});
console.log(init(), init());
```

```console
$ node closures.ts
3
101
4
1
6 15
81
  cache hit for 9
81
initializing
42 42
```

---

[← Previous: Function Overloads](14-function-overloads.md) · [Contents](../README.md) · [Next: Recursion →](16-recursion.md)
