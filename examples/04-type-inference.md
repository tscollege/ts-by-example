# Type Inference

You rarely need to write types for local variables. The compiler infers them from how a value is created and used. A good rule of thumb is to annotate function parameters and public boundaries, and let inference handle the rest.

```ts
// The compiler infers `string`, `number` and `boolean` from these
// initial values.
let name = "Ada";
let age = 36;
let admin = false;
console.log(name, age, admin);

// `const` gives a narrower type. A `let` of a string literal widens to
// `string` because it may later hold any string, but a `const` can
// never change, so its type is the literal itself: "Ada".
const fixed = "Ada";
const exactlyThis: "Ada" = fixed;
console.log(exactlyThis);

// Function return types are inferred from the `return` statements.
// `double` returns `number` and we did not have to say so.
function double(n: number) {
  return n * 2;
}
const result = double(21);
console.log(result);

// Array element types are inferred too. This is `(string | number)[]`.
const mixed = ["a", 1, "b", 2];
console.log(mixed.length);

// Contextual typing: a callback passed to a typed function gets its
// parameter types from the context. `n` is a `number` below without
// an annotation, because `map` is called on a `number[]`.
const squares = [1, 2, 3].map((n) => n * n);
console.log(squares);

// Empty collections have nothing to infer from, so annotate them.
// Without the annotation the element type would be guessed from
// later `push` calls, which is easy to get wrong.
const names: string[] = [];
names.push("Grace");
// @ts-expect-error Argument of type 'number' is not assignable to parameter of type 'string'.
names.push(42);
console.log(names);

// You can still annotate when you want to widen or document the type.
let id: string | number = "abc-1";
id = 1;
console.log(id);

// Even when you annotate a union, assignment narrows it: after the
// assignment below the compiler knows `value` is a `string`, so
// string methods are available.
let value: string | number = "text";
console.log(value.toUpperCase());
```

```console
$ node type-inference.ts
Ada 36 false
Ada
42
4
[ 1, 4, 9 ]
[ 'Grace', 42 ]
1
TEXT
```

---

[← Previous: Variables](03-variables.md) · [Contents](../README.md) · [Next: Literal Types →](05-literal-types.md)
