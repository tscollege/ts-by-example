# Tuples

A tuple is an array with a fixed number of elements, where each position has its own type. Tuples are common for returning several values from a function and for describing structured data without naming every field.

```ts
// Each position has a type. This is `[string, number]`.
const entry: [string, number] = ["Ada", 36];
console.log(entry[0], entry[1]);

// The compiler knows the length, so an out-of-range index is an error.
// @ts-expect-error Tuple type '[string, number]' of length '2' has no element at index '2'.
console.log(entry[2]);

// The element order matters.
// @ts-expect-error Type 'string' is not assignable to type 'number'.
const wrong: [string, number] = ["Ada", "36"];

// Labels document what each element means. They do not change how
// you use the tuple.
type Range = [start: number, end: number];

function span([start, end]: Range): number {
  return end - start;
}
console.log(span([10, 25]));

// Destructuring pulls elements into named variables.
const [name, age] = entry;
console.log(`${name} is ${age}`);

// Optional elements come after required ones.
type Point = [x: number, y: number, z?: number];
const flat: Point = [1, 2];
const deep: Point = [1, 2, 3];
console.log(flat.length, deep.length);

// A rest element makes the tuple variable-length, with a fixed
// start. This one is "a string, then any number of numbers".
type Scores = [name: string, ...scores: number[]];
const result: Scores = ["Ada", 90, 85, 100];
const [who, ...marks] = result;
console.log(who, marks);

// `as const` freezes a literal into a readonly tuple with literal
// types. Without it you would get `(string | number)[]`.
const config = ["localhost", 8080] as const;
console.log(config);

// `readonly` tuples cannot be mutated.
const fixed: readonly [number, number] = [1, 2];
// @ts-expect-error Property 'push' does not exist on type 'readonly [number, number]'.
fixed.push(3);

// A tuple is still an array at runtime.
console.log(Array.isArray(entry));

// Tuples work well for pairs, such as the result of `Object.entries`
// or entries you pass to a `Map`.
const lookup = new Map<string, number>([
  ["one", 1],
  ["two", 2],
]);
const pairs: [string, number][] = [...lookup];
console.log(pairs);
```

```console
$ node tuples.ts
Ada 36
undefined
15
Ada is 36
2 3
Ada [ 90, 85, 100 ]
[ 'localhost', 8080 ]
true
[ [ 'one', 1 ], [ 'two', 2 ] ]
```

---

[← Previous: Arrays](18-arrays.md) · [Contents](../README.md) · [Next: Objects →](20-objects.md)
