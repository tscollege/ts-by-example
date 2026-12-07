# Generics

Generics let you write code that works with many types while keeping the relationship between them. A type parameter, written in angle brackets, is a placeholder that is filled in with a real type at each use. It is how `Array<T>`, `Promise<T>` and `Map<K, V>` work, and how you write your own reusable functions and types.

```ts
// Without generics you must give up type information, or repeat the
// function once per type.
function firstAny(items: any[]): any {
  return items[0];
}

// With a type parameter `T` the input and output are linked: an array
// of strings gives a string, an array of numbers gives a number.
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const s = first(["a", "b"]); // string | undefined
const n = first([1, 2, 3]); // number | undefined
console.log(s, n, firstAny([true]));

// You rarely write the type argument. The compiler infers it. You
// can state it when inference needs help, such as for an empty array.
const empty = first<string>([]);
console.log(empty);

// Several type parameters.
function pair<A, B>(a: A, b: B): [A, B] {
  return [a, b];
}
console.log(pair("age", 36));

// Generic arrow functions work the same way.
const identity = <T>(value: T): T => value;
console.log(identity<number>(5), identity("x"));

// Generic types: a container that remembers what it holds.
type Box<T> = { value: T };
const numberBox: Box<number> = { value: 42 };
const stringBox: Box<string> = { value: "text" };
console.log(numberBox.value + 1, stringBox.value.toUpperCase());

// A generic interface with a method that uses the parameter.
interface Stack<T> {
  push(item: T): void;
  pop(): T | undefined;
  readonly size: number;
}

function createStack<T>(): Stack<T> {
  const items: T[] = [];
  return {
    push: (item) => void items.push(item),
    pop: () => items.pop(),
    get size() {
      return items.length;
    },
  };
}

const numbers = createStack<number>();
numbers.push(1);
numbers.push(2);
console.log(numbers.pop(), numbers.size);
// @ts-expect-error Argument of type 'string' is not assignable to parameter of type 'number'.
numbers.push("three");

// A default type is used when the argument is omitted.
type Response<T = string> = { ok: boolean; body: T };
const text: Response = { ok: true, body: "plain" };
const json: Response<{ id: number }> = { ok: true, body: { id: 1 } };
console.log(text.body, json.body.id);

// Generic functions that take functions. `map` here is a simplified
// version of `Array.prototype.map`, with the types flowing through.
function map<T, U>(items: T[], fn: (item: T) => U): U[] {
  const result: U[] = [];
  for (const item of items) result.push(fn(item));
  return result;
}
const lengths = map(["one", "three"], (word) => word.length); // number[]
console.log(lengths);

// A generic class is covered in the Classes section. The syntax is
// the same: `class Queue<T> { ... }`.
```

```console
$ node generics.ts
a 1 true
undefined
[ 'age', 36 ]
5 x
43 TEXT
2 1
plain 1
[ 3, 5 ]
```

---

[← Previous: Never and Exhaustiveness](43-never-and-exhaustiveness.md) · [Contents](../README.md) · [Next: Generic Constraints →](45-generic-constraints.md)
