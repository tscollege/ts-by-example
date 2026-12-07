# Literal Types

A literal type describes exactly one value. `"left"` is a type, and so is `42` and `true`. Combine several literals with `|` and you get a precise union, which is TypeScript's answer to enums for many everyday cases.

```ts
// A union of string literals. Only these three values are allowed.
type Alignment = "left" | "center" | "right";

function align(text: string, to: Alignment, width: number): string {
  switch (to) {
    case "left":
      return text.padEnd(width);
    case "right":
      return text.padStart(width);
    case "center": {
      const left = Math.floor((width - text.length) / 2);
      return text.padStart(text.length + left).padEnd(width);
    }
  }
}

console.log(`[${align("ts", "left", 6)}]`);
console.log(`[${align("ts", "center", 6)}]`);
console.log(`[${align("ts", "right", 6)}]`);

// Anything else is rejected at compile time.
// @ts-expect-error Argument of type '"justify"' is not assignable to parameter of type 'Alignment'.
align("ts", "justify", 6);

// Number and boolean literals work the same way.
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;

function roll(): DiceRoll {
  return 4;
}
console.log(roll());

// A `const` declaration keeps the literal type, but a `let` or an
// object property widens it to `string` unless you say otherwise.
const direction = "left";
const asAlignment: Alignment = direction; // fine, `direction` is "left"
console.log(asAlignment);

let widened = "left";
// @ts-expect-error Type 'string' is not assignable to type 'Alignment'.
const broken: Alignment = widened;
console.log(widened, broken);

// Fix the widening by annotating the variable, or by using `as const`
// (see the Readonly example).
let narrow: Alignment = "left";
narrow = "right";
console.log(narrow);

// Literal types shine in object properties and function results,
// where they act as tags that the compiler can follow.
type Result = { ok: true; value: number } | { ok: false; error: string };

function parse(text: string): Result {
  const n = Number(text);
  return Number.isNaN(n) ? { ok: false, error: `not a number: ${text}` } : { ok: true, value: n };
}

for (const input of ["12", "twelve"]) {
  const r = parse(input);
  if (r.ok) {
    console.log("value", r.value);
  } else {
    console.log("error", r.error);
  }
}
```

```console
$ node literal-types.ts
[ts    ]
[  ts  ]
[    ts]
4
left
left left
right
value 12
error not a number: twelve
```

---

[← Previous: Type Inference](04-type-inference.md) · [Contents](../README.md) · [Next: If/Else →](06-if-else.md)
