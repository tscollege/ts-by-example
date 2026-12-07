# Iterators

An iterator is an object with a `next()` method that returns `{ value, done }`. An iterable is an object that can produce an iterator through a `[Symbol.iterator]()` method. `for...of`, spread, destructuring, `Array.from`, and the `Map` and `Set` constructors all consume iterables. TypeScript describes them with the `Iterable<T>` and `Iterator<T>` types.

```ts
// An iterator by hand. Each call to `next` returns the next value,
// then `{ done: true }` at the end.
function countTo(limit: number): Iterator<number> {
  let current = 1;
  return {
    next(): IteratorResult<number> {
      return current <= limit ? { value: current++, done: false } : { value: undefined, done: true };
    },
  };
}
const it = countTo(2);
console.log(it.next(), it.next(), it.next());

// An iterable object: it has a `[Symbol.iterator]` method returning
// an iterator. Once it does, every language feature works with it.
class Range implements Iterable<number> {
  start: number;
  end: number;

  constructor(start: number, end: number) {
    this.start = start;
    this.end = end;
  }

  [Symbol.iterator](): Iterator<number> {
    let current = this.start;
    const end = this.end;
    return {
      next: () => (current < end ? { value: current++, done: false } : { value: undefined, done: true }),
    };
  }
}

const range = new Range(1, 5);
for (const n of range) {
  console.log("for-of", n);
}
console.log([...range], Math.max(...range));
const [first, second] = range;
console.log(first, second);
console.log(Array.from(range, (n) => n * n), new Set(range).size);

// Built-in collections give you iterators via methods.
const map = new Map([["a", 1], ["b", 2]]);
const keys = map.keys();
console.log(keys.next(), [...keys]);

// Iterator helpers (`map`, `filter`, `take`, `toArray` and more, in
// Node 22 and later) work lazily on iterators, much like array
// methods but without building intermediate arrays. Here they run on
// an endless generator and only do as much work as `take` asks for.
function* naturals(): Generator<number> {
  let n = 1;
  while (true) yield n++;
}
const evenSquares = naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(3)
  .toArray();
console.log(evenSquares);

// `Iterator.from` wraps any iterable or iterator-like object to give
// it the helper methods.
console.log(Iterator.from(range).map((n) => n * 10).toArray());

// Use `return` for cleanup. `for...of` calls it when you `break`.
const closable: Iterable<number> = {
  [Symbol.iterator]() {
    let n = 0;
    return {
      next: () => ({ value: n++, done: false }),
      return: () => {
        console.log("cleanup");
        return { value: undefined, done: true };
      },
    };
  },
};
for (const n of closable) {
  if (n === 2) break;
}

// Strings, arrays and typed arrays are iterable. A plain object is not.
const plain = { a: 1 };
function unused() {
  // @ts-expect-error Type '{ a: number; }' must have a '[Symbol.iterator]()' method that returns an iterator.
  for (const x of plain) console.log(x);
}
void unused;
```

```console
$ node iterators.ts
{ value: 1, done: false } { value: 2, done: false } { value: undefined, done: true }
for-of 1
for-of 2
for-of 3
for-of 4
[ 1, 2, 3, 4 ] 4
1 2
[ 1, 4, 9, 16 ] 4
{ value: 'a', done: false } [ 'b' ]
[ 4, 16, 36 ]
[ 10, 20, 30, 40 ]
cleanup
```

---

[← Previous: Static Members](62-static-members.md) · [Contents](../README.md) · [Next: Generators →](64-generators.md)
