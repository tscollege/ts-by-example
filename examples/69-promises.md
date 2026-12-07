# Promises

A `Promise<T>` stands for a value of type `T` that will be available later, or an error if it never arrives. Promises are how JavaScript represents asynchronous work: timers, files, network calls. A promise is pending, then settles once, either fulfilled with a value or rejected with a reason.

```ts
// Create a promise with an executor that calls `resolve` or `reject`.
// The type argument says what a successful result looks like.
function delay<T>(ms: number, value: T): Promise<T> {
  return new Promise((resolve) => {
    setTimeout(() => resolve(value), ms);
  });
}

function failAfter(ms: number, message: string): Promise<never> {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error(message)), ms);
  });
}

// `then` registers a callback for the result and returns a new
// promise, so calls chain. The value flows through each step.
delay(10, 21)
  .then((n) => n * 2)
  .then((n) => `answer: ${n}`)
  .then((text) => console.log(text));

// `catch` handles a rejection anywhere earlier in the chain, and
// `finally` runs either way without seeing the value.
failAfter(20, "nope")
  .then(() => console.log("not reached"))
  .catch((error: unknown) => console.log("caught:", error instanceof Error ? error.message : error))
  .finally(() => console.log("finally"));

// Already-settled promises.
Promise.resolve("ready").then(console.log);
Promise.reject(new Error("rejected early")).catch((e: Error) => console.log(e.message));

// `Promise.withResolvers` hands you the promise together with its
// controls, for when the result is produced somewhere else.
const { promise, resolve } = Promise.withResolvers<string>();
promise.then((value) => console.log("resolved from outside:", value));
setTimeout(() => resolve("done"), 30);

// Ordering. Synchronous code runs first, then promise callbacks (the
// microtask queue), then timers (the macrotask queue).
console.log("1: synchronous");
setTimeout(() => console.log("4: timer"), 0);
Promise.resolve().then(() => console.log("3: promise callback"));
queueMicrotask(() => console.log("3b: microtask"));
console.log("2: still synchronous");

// A promise runs its executor immediately, but the callbacks passed
// to `then` always run later, never synchronously.
new Promise<void>((resolve) => {
  console.log("executor runs right away");
  resolve();
}).then(() => console.log("then runs later"));
```

```console
$ node promises.ts
1: synchronous
2: still synchronous
executor runs right away
ready
rejected early
3: promise callback
3b: microtask
then runs later
4: timer
answer: 42
caught: nope
finally
resolved from outside: done
```

---

[← Previous: Resource Management](68-resource-management.md) · [Contents](../README.md) · [Next: Async/Await →](70-async-await.md)
