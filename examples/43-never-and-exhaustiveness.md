# Never and Exhaustiveness

`never` is the type with no values. It is the return type of a function that never finishes normally (it always throws or loops forever), and it is what a variable becomes when every possibility has been ruled out. That second use gives you exhaustiveness checking: a compile error whenever you forget a case.

```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; size: number };

// After every case has been handled, `shape` has the type `never`.
// A helper that takes `never` fails to compile if any case is missing.
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.size ** 2;
    default:
      // `shape` is `never` here, so this compiles.
      return assertNever(shape);
  }
}
console.log(area({ kind: "square", size: 3 }));

// Now suppose a new member is added to the union.
type Shape2 = Shape | { kind: "triangle"; base: number; height: number };

function area2(shape: Shape2): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.size ** 2;
    default:
      // The compiler reports an error here, because `shape` is still
      // the triangle, and a triangle is not assignable to `never`.
      // @ts-expect-error Argument of type '{ kind: "triangle"; base: number; height: number; }' is not assignable to parameter of type 'never'.
      return assertNever(shape);
  }
}
// The error reminds you to add the missing `case "triangle"`.

// At runtime the guard still protects you if bad data slips through
// from outside the type system.
try {
  area2({ kind: "hexagon" } as unknown as Shape2);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// `never` is the return type of functions that cannot return.
function fail(message: string): never {
  throw new Error(message);
}

// The compiler uses this for flow analysis. After `fail`, the code
// is unreachable, so `value` below is known to be a string.
function requireString(value: string | undefined): string {
  if (value === undefined) {
    fail("value required");
  }
  return value;
}
console.log(requireString("ok"));

// `never` disappears from unions, because it has no values.
type Only = string | never; // just `string`
const only: Only = "fine";
console.log(only);

// And it is the result of impossible intersections or filters.
type Impossible = string & number; // never
type NoStrings = Exclude<string | number, string>; // number
const n: NoStrings = 1;
console.log(n);

// Exhaustiveness without a helper: a function with a declared return
// type must return on every path, otherwise the compiler complains.
function label(shape: Shape): string {
  switch (shape.kind) {
    case "circle":
      return "round";
    case "square":
      return "boxy";
  }
}
console.log(label({ kind: "circle", radius: 1 }));

// Remove a case from `label`, and the compiler reports "Function lacks
// ending return statement and return type does not include 'undefined'."
```

```console
$ node never-and-exhaustiveness.ts
9
Unexpected value: {"kind":"hexagon"}
ok
fine
1
round
```

---

[← Previous: Unknown and Any](42-unknown-and-any.md) · [Contents](../README.md) · [Next: Generics →](44-generics.md)
