# Narrowing

Narrowing is the compiler following your checks. When code tests a value with `typeof`, `instanceof`, `in`, equality, or truthiness, TypeScript narrows its type in the branches that follow. This is the mechanism that makes unions practical.

```ts
// `typeof` narrows primitives.
function double(value: string | number): string | number {
  if (typeof value === "string") {
    return value.repeat(2); // string
  }
  return value * 2; // number
}
console.log(double("ab"), double(4));

// Truthiness removes `null`, `undefined`, `0`, `""` and `false`.
function length(text: string | null | undefined): number {
  if (!text) return 0;
  return text.length; // string
}
console.log(length("hello"), length(null), length(""));

// Equality narrows to the compared literal, and `!= null` removes
// both `null` and `undefined` at once.
function show(x: string | number | null | undefined): string {
  if (x != null) {
    return `has ${x}`; // string | number
  }
  return "nothing";
}
console.log(show(0), show(undefined));

// `in` narrows object unions by property name.
type Fish = { swim: () => string };
type Bird = { fly: () => string };

function move(animal: Fish | Bird): string {
  if ("swim" in animal) {
    return animal.swim(); // Fish
  }
  return animal.fly(); // Bird
}
console.log(move({ swim: () => "splash" }), move({ fly: () => "flap" }));

// `instanceof` narrows to a class.
function describe(value: Date | RegExp | string): string {
  if (value instanceof Date) return `date ${value.getUTCFullYear()}`;
  if (value instanceof RegExp) return `pattern ${value.source}`;
  return `text ${value}`;
}
console.log(describe(new Date(0)), describe(/a+/), describe("x"));

// `Array.isArray` narrows to arrays.
function toArray<T>(value: T | T[]): T[] {
  return Array.isArray(value) ? value : [value];
}
console.log(toArray(1), toArray([1, 2]));

// Early returns and `throw` narrow the code after them.
function mustBeString(value: unknown): string {
  if (typeof value !== "string") {
    throw new TypeError("expected a string");
  }
  return value.toUpperCase(); // `value` is a string from here on
}
console.log(mustBeString("ok"));

// Assignment narrows a declared union.
let id: string | number = "abc";
console.log(id.length); // string, because of the assignment
id = 5;
console.log(id.toFixed(1)); // number

// Narrowing works through `switch`.
function area(shape: { kind: "square"; size: number } | { kind: "circle"; radius: number }) {
  switch (shape.kind) {
    case "square":
      return shape.size ** 2;
    case "circle":
      return Math.round(Math.PI * shape.radius ** 2);
  }
}
console.log(area({ kind: "square", size: 3 }), area({ kind: "circle", radius: 2 }));

// Narrowing does not survive a function boundary for `let` variables
// that might be reassigned, because the callback may run later.
let current: string | undefined = "now";
const read = () => {
  // @ts-expect-error 'current' is possibly 'undefined'.
  return current.length;
};
current = undefined;
void read;
```

```console
$ node narrowing.ts
abab 8
5 0 0
has 0 nothing
splash flap
date 1970 pattern a+ text x
[ 1 ] [ 1, 2 ]
OK
3
5.0
9 13
```

---

[← Previous: Intersection Types](37-intersection-types.md) · [Contents](../README.md) · [Next: Discriminated Unions →](39-discriminated-unions.md)
