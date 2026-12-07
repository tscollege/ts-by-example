# Async Iterators

An async iterator is like an iterator whose `next()` returns a promise. It models a sequence of values that arrive over time: pages from an API, lines of a file, events from a socket. Consume one with `for await...of`, and produce one with an `async function*`.

```ts
import { Readable } from "node:stream";

const sleep = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

// An async generator `yield`s values and can `await` between them.
// Its type is `AsyncGenerator<Yielded, Returned, Accepted>`.
async function* ticker(count: number): AsyncGenerator<number> {
  for (let i = 1; i <= count; i++) {
    await sleep(5);
    yield i;
  }
}

// `for await...of` waits for each value in turn.
for await (const tick of ticker(3)) {
  console.log("tick", tick);
}

// A realistic source: a paginated API where each page is a request.
type Page = { items: string[]; next: number | null };

async function fetchPage(page: number): Promise<Page> {
  await sleep(5);
  const pages: Page[] = [
    { items: ["a", "b"], next: 1 },
    { items: ["c", "d"], next: 2 },
    { items: ["e"], next: null },
  ];
  return pages[page] ?? { items: [], next: null };
}

async function* allItems(): AsyncGenerator<string> {
  let page: number | null = 0;
  while (page !== null) {
    const result = await fetchPage(page);
    console.log(`  (fetched page ${page})`);
    yield* result.items; // `yield*` works with sync iterables here
    page = result.next;
  }
}

// The caller sees one flat stream, and later pages are only
// requested if the loop continues.
for await (const item of allItems()) {
  console.log(item);
  if (item === "c") break; // pages after this one are never fetched
}

// Collect a whole async iterable into an array with `Array.fromAsync`.
console.log(await Array.fromAsync(ticker(3)));

// Transform an async stream with another async generator.
async function* map<T, U>(source: AsyncIterable<T>, fn: (item: T) => U): AsyncGenerator<U> {
  for await (const item of source) {
    yield fn(item);
  }
}
async function* take<T>(source: AsyncIterable<T>, count: number): AsyncGenerator<T> {
  if (count <= 0) return;
  let seen = 0;
  for await (const item of source) {
    yield item;
    if (++seen >= count) return;
  }
}
console.log(await Array.fromAsync(take(map(ticker(100), (n) => n * n), 4)));

// Your own object becomes async iterable with `[Symbol.asyncIterator]`.
class Countdown implements AsyncIterable<number> {
  from: number;
  constructor(from: number) {
    this.from = from;
  }
  async *[Symbol.asyncIterator](): AsyncGenerator<number> {
    for (let n = this.from; n > 0; n--) {
      await sleep(1);
      yield n;
    }
  }
}
const numbers: number[] = [];
for await (const n of new Countdown(3)) numbers.push(n);
console.log(numbers);

// `for await` also accepts a plain iterable of promises, awaiting each.
for await (const value of [Promise.resolve("first"), "second", sleep(1).then(() => "third")]) {
  console.log(value);
}

// Node's streams are async iterable. For example, an in-memory
// `Readable` yields chunks you can loop over.
for await (const chunk of Readable.from(["x", "y", "z"])) {
  console.log("chunk", chunk);
}
```

```console
$ node async-iterators.ts
tick 1
tick 2
tick 3
  (fetched page 0)
a
b
  (fetched page 1)
c
[ 1, 2, 3 ]
[ 1, 4, 9, 16 ]
[ 3, 2, 1 ]
first
second
third
chunk x
chunk y
chunk z
```

---

[← Previous: Promise Combinators](71-promise-combinators.md) · [Contents](../README.md) · [Next: Abort and Timeouts →](73-abort-and-timeouts.md)
