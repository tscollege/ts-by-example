# Promise Combinators

Four static methods on `Promise` combine several promises into one: `all` waits for every result, `allSettled` waits for every outcome, `race` takes the first to settle, and `any` takes the first to succeed. TypeScript keeps track of the result types, including tuples for fixed lists.

```ts
const delay = <T>(ms: number, value: T) =>
  new Promise<T>((resolve) => setTimeout(() => resolve(value), ms));
const failAfter = (ms: number, message: string) =>
  new Promise<never>((_, reject) => setTimeout(() => reject(new Error(message)), ms));

// `Promise.all` fulfills with an array of results in the same order
// as the inputs, whichever finishes first. For a tuple of different
// types the result is a tuple, so each element has its own type.
const [number, text, flag] = await Promise.all([delay(30, 1), delay(10, "two"), delay(20, true)]);
console.log(number + 1, text.toUpperCase(), !flag);

// If any promise rejects, `Promise.all` rejects immediately with that
// reason. The others keep running but their results are ignored.
try {
  await Promise.all([delay(50, "slow"), failAfter(10, "one failed")]);
} catch (error) {
  console.log("all failed fast:", error instanceof Error ? error.message : error);
}

// `Promise.allSettled` never rejects. It reports each outcome, so you
// can handle partial failure. Each entry is `fulfilled` or `rejected`.
const settled = await Promise.allSettled([delay(10, "ok"), failAfter(10, "bad")]);
for (const result of settled) {
  if (result.status === "fulfilled") {
    console.log("fulfilled:", result.value);
  } else {
    console.log("rejected:", (result.reason as Error).message);
  }
}

// `Promise.race` settles like the first promise to settle, whether
// that is a success or a failure. A classic use is a timeout.
const winner = await Promise.race([delay(30, "slow"), delay(10, "fast")]);
console.log("race winner:", winner);

async function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  return Promise.race([promise, failAfter(ms, `timed out after ${ms}ms`)]);
}
try {
  await withTimeout(delay(100, "too slow"), 20);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// `Promise.any` fulfills with the first success and ignores
// failures. It rejects with an `AggregateError` only if all fail.
const firstSuccess = await Promise.any([failAfter(5, "x"), delay(20, "second"), delay(40, "third")]);
console.log("any:", firstSuccess);

try {
  await Promise.any([failAfter(5, "a"), failAfter(10, "b")]);
} catch (error) {
  if (error instanceof AggregateError) {
    console.log("all failed:", error.errors.map((e: Error) => e.message));
  }
}

// An array of promises of the same type gives an array result.
const ids = [1, 2, 3];
const squares = await Promise.all(ids.map((id) => delay(10 * (4 - id), id * id)));
console.log(squares);

// Limit concurrency by working in batches, when you must not fire
// hundreds of requests at once.
async function mapInBatches<T, R>(items: T[], size: number, fn: (item: T) => Promise<R>): Promise<R[]> {
  const results: R[] = [];
  for (let i = 0; i < items.length; i += size) {
    const batch = items.slice(i, i + size);
    results.push(...(await Promise.all(batch.map(fn))));
  }
  return results;
}
const batched = await mapInBatches([1, 2, 3, 4, 5], 2, async (n) => {
  console.log("  start", n);
  await delay(5, null);
  return n * 10;
});
console.log(batched);
```

```console
$ node promise-combinators.ts
2 TWO false
all failed fast: one failed
fulfilled: ok
rejected: bad
race winner: fast
timed out after 20ms
any: second
all failed: [ 'a', 'b' ]
[ 1, 4, 9 ]
  start 1
  start 2
  start 3
  start 4
  start 5
[ 10, 20, 30, 40, 50 ]
```

---

[← Previous: Async/Await](70-async-await.md) · [Contents](../README.md) · [Next: Async Iterators →](72-async-iterators.md)
