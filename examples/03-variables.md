# Variables

Variables are declared with `const` and `let`. Use `const` unless you need to reassign, and never use `var`. Every variable has a type, either written by you as an annotation or worked out by the compiler from the initial value.

```ts
// `const` creates a binding that cannot be reassigned.
const language = "TypeScript";

// `let` creates a binding that can be. The type is inferred from
// the initial value, so `version` is a `number`.
let version = 7;
version = 7.1;
console.log(language, version);

// Assigning a value of another type is a compile-time error. The
// `@ts-expect-error` comment tells the compiler that we know the next
// line is wrong, so that this file still compiles. If the line ever
// became valid, the compiler would complain about the unused comment.
// @ts-expect-error Type 'string' is not assignable to type 'number'.
version = "seven";

// You can write the type yourself with an annotation.
const year: number = 2026;

// A variable declared without a value needs an annotation, because
// there is nothing to infer from. TypeScript tracks that it is
// assigned before it is read.
let message: string;
if (year > 2000) {
  message = "modern";
} else {
  message = "ancient";
}
console.log(message);

// Declare several variables in one statement.
const [x, y] = [1, 2];
console.log(x + y);

// `const` stops reassignment, not mutation. The object below can
// still change, but `point` always refers to the same object.
const point = { x: 1, y: 2 };
point.x = 10;
console.log(point);

// Variables are block scoped. `inner` does not exist outside the braces.
{
  const inner = "only in here";
  console.log(inner);
}
```

```console
$ node variables.ts
TypeScript 7.1
modern
3
{ x: 10, y: 2 }
only in here
```

The `@ts-expect-error` line is only a compile-time check, so Node runs the file normally and `version` becomes `"seven"` after that line. That is why you should run `tsc`: the runtime will happily do what the types forbid.

---

[← Previous: Values](02-values.md) · [Contents](../README.md) · [Next: Type Inference →](04-type-inference.md)
