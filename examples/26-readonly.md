# Readonly

TypeScript lets you mark data as read-only so that accidental mutation becomes a compile error. This is a compile-time promise only. Nothing stops mutation at runtime unless you also freeze the object, but the compiler will hold every caller to it.

```ts
// A `readonly` property cannot be assigned after creation.
type Point = { readonly x: number; readonly y: number };
const p: Point = { x: 1, y: 2 };
// @ts-expect-error Cannot assign to 'x' because it is a read-only property.
p.x = 10;

// `Readonly<T>` makes every property readonly in one go.
type User = { name: string; tags: string[] };
const user: Readonly<User> = { name: "Ada", tags: ["admin"] };
// @ts-expect-error Cannot assign to 'name' because it is a read-only property.
user.name = "Grace";

// It is shallow, however. The array inside is still mutable.
user.tags.push("editor");

// Remember that `readonly` is erased before the code runs. The compiler
// rejected the assignment above, but Node executes it anyway, which is
// why the output below shows "Grace".
console.log(user);

// `readonly T[]` (or `ReadonlyArray<T>`) is an array without the
// mutating methods. Functions that only read should accept it, since
// a normal `T[]` is assignable to it.
function total(values: readonly number[]): number {
  // @ts-expect-error Property 'push' does not exist on type 'readonly number[]'.
  values.push(0);
  return values.reduce((sum, n) => sum + n, 0);
}
console.log(total([1, 2, 3]));

// The other direction does not work: a readonly array cannot be
// passed where a mutable array is required.
const fixed: readonly number[] = [1, 2, 3];
// @ts-expect-error The type 'readonly number[]' is 'readonly' and cannot be assigned to the mutable type 'number[]'.
const mutable: number[] = fixed;
console.log(mutable);

// `ReadonlyMap` and `ReadonlySet` exist too.
const lookup: ReadonlyMap<string, number> = new Map([["a", 1]]);
console.log(lookup.get("a"));

// `as const` turns a literal into the narrowest possible readonly type:
// readonly properties, literal types, and readonly tuples.
const settings = {
  mode: "dark",
  sizes: [10, 20],
} as const;
// settings: { readonly mode: "dark"; readonly sizes: readonly [10, 20] }
// @ts-expect-error Cannot assign to 'mode' because it is a read-only property.
settings.mode = "light";

// That gives you a union of literals from a list of values.
const levels = ["low", "medium", "high"] as const;
type Level = (typeof levels)[number];
const chosen: Level = "medium";
console.log(chosen, levels.includes("low"));

// For protection at runtime, `Object.freeze` stops changes (in strict
// mode, such as in modules, it throws) and gives a readonly type.
const frozen = Object.freeze({ n: 1 });
try {
  // @ts-expect-error Cannot assign to 'n' because it is a read-only property.
  frozen.n = 2;
} catch (error) {
  console.log(error instanceof TypeError ? "frozen!" : error);
}
```

```console
$ node readonly.ts
{ name: 'Grace', tags: [ 'admin', 'editor' ] }
6
[ 1, 2, 3 ]
1
medium true
frozen!
```

---

[← Previous: Spread](25-spread.md) · [Contents](../README.md) · [Next: Strings →](27-strings.md)
