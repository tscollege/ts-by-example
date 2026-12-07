# Generators

A generator function, declared with `function*`, produces a sequence of values lazily. Each `yield` pauses the function and hands a value to the caller, which resumes it by asking for the next one. Generators are the easiest way to write an iterator, and they make infinite sequences practical.

```ts
// `function*` returns a `Generator`. The type parameters are the type
// yielded, the type returned at the end, and the type accepted by `next`.
function* countTo(limit: number): Generator<number, string, void> {
  for (let i = 1; i <= limit; i++) {
    yield i;
  }
  return "finished";
}

// Generators are iterable, so `for...of` and spread work. Note that
// the return value (`"finished"`) is not part of the iteration.
console.log([...countTo(3)]);

// Driving one by hand shows the protocol.
const gen = countTo(2);
console.log(gen.next(), gen.next(), gen.next(), gen.next());

// Nothing runs until you ask. This body executes step by step, which
// makes infinite sequences safe.
function* fibonacci(): Generator<number> {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

function* take<T>(count: number, source: Iterable<T>): Generator<T> {
  if (count <= 0) return;
  let taken = 0;
  for (const item of source) {
    yield item;
    if (++taken >= count) return;
  }
}
console.log([...take(10, fibonacci())]);

// `yield*` delegates to another iterable.
function* flatten<T>(nested: (T | T[])[]): Generator<T> {
  for (const item of nested) {
    if (Array.isArray(item)) {
      yield* item;
    } else {
      yield item;
    }
  }
}
console.log([...flatten([1, [2, 3], 4, [5]])]);

// Values can flow in too. The argument to `next` becomes the value of
// the `yield` expression inside.
function* accumulator(): Generator<number, void, number> {
  let total = 0;
  while (true) {
    const received: number = yield total;
    total += received;
  }
}
const acc = accumulator();
acc.next(); // run to the first yield; the first argument is ignored
console.log(acc.next(5).value, acc.next(10).value, acc.next(1).value);

// A class can use a generator method to become iterable.
class Playlist implements Iterable<string> {
  songs: string[] = ["intro", "verse", "chorus"];

  *[Symbol.iterator](): Generator<string> {
    for (const song of this.songs) {
      yield song.toUpperCase();
    }
  }
}
console.log([...new Playlist()]);

// A generator that reads lazily, one chunk at a time. The work for
// later chunks is not done if you stop early.
function* chunks<T>(items: T[], size: number): Generator<T[]> {
  for (let i = 0; i < items.length; i += size) {
    console.log("  making chunk at", i);
    yield items.slice(i, i + size);
  }
}
for (const chunk of chunks([1, 2, 3, 4, 5, 6], 2)) {
  console.log(chunk);
  if (chunk.includes(3)) break;
}

// `try/finally` inside a generator runs when the consumer stops early.
function* resource(): Generator<number> {
  try {
    yield 1;
    yield 2;
  } finally {
    console.log("released");
  }
}
for (const n of resource()) {
  console.log("got", n);
  break;
}
```

```console
$ node generators.ts
[ 1, 2, 3 ]
{ value: 1, done: false } { value: 2, done: false } { value: 'finished', done: true } { value: undefined, done: true }
[
  0, 1,  1,  2,  3,
  5, 8, 13, 21, 34
]
[ 1, 2, 3, 4, 5 ]
5 15 16
[ 'INTRO', 'VERSE', 'CHORUS' ]
  making chunk at 0
[ 1, 2 ]
  making chunk at 2
[ 3, 4 ]
got 1
released
```

---

[← Previous: Iterators](63-iterators.md) · [Contents](../README.md) · [Next: Errors →](65-errors.md)
