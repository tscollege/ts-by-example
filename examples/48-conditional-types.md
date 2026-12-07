# Conditional Types

A conditional type picks one of two types based on a check: `T extends U ? X : Y`. It is an if-else for types. Combined with generics, it lets one declaration describe many outcomes, and it is the basis of most of the built-in utility types.

```ts
// If `T` is a string, the result is `"yes"`, otherwise `"no"`.
type IsString<T> = T extends string ? "yes" : "no";

const a: IsString<string> = "yes";
const b: IsString<number> = "no";
const c: IsString<"literal"> = "yes"; // literals extend string
console.log(a, b, c);

// Conditional types distribute over unions. Each member is checked
// on its own and the results are joined.
type ToArray<T> = T extends unknown ? T[] : never;
const arrays: ToArray<string | number> = ["a"]; // string[] | number[]
console.log(arrays);

// To check a union as a whole, wrap both sides in a tuple.
type IsUnion<T> = [T] extends [string] ? "all strings" : "not all strings";
const d: IsUnion<"a" | "b"> = "all strings";
const e: IsUnion<"a" | 1> = "not all strings";
console.log(d, e);

// The built-in utilities `Exclude`, `Extract` and `NonNullable`
// are conditional types.
type NoNumbers = Exclude<string | number | boolean, number>; // string | boolean
type OnlyStrings = Extract<string | number | "x", string>; // string
type Present = NonNullable<string | null | undefined>; // string
const x: NoNumbers = true;
const y: OnlyStrings = "text";
const z: Present = "here";
console.log(x, y, z);

// Define your own with `never` to filter.
type Without<T, U> = T extends U ? never : T;
type Letters = Without<"a" | "b" | "c", "b">; // "a" | "c"
const letter: Letters = "c";
console.log(letter);

// A conditional type that unwraps a layer, only when present.
type Unwrap<T> = T extends Promise<infer U> ? U : T;
const unwrapped: Unwrap<Promise<number>> = 42;
const untouched: Unwrap<string> = "same";
console.log(unwrapped, untouched);

// Use them in function signatures to compute the return type from
// the argument type.
type Parsed<T extends string | number> = T extends string ? number : string;

function convert<T extends string | number>(value: T): Parsed<T> {
  // The compiler cannot verify the body against a deferred conditional
  // type, so the branches need assertions.
  return (typeof value === "string" ? Number(value) : String(value)) as Parsed<T>;
}
const fromString = convert("42"); // number
const fromNumber = convert(42); // string
console.log(fromString + 1, fromNumber + 1);

// Chains of conditions work like `else if`.
type TypeName<T> = T extends string
  ? "string"
  : T extends number
    ? "number"
    : T extends boolean
      ? "boolean"
      : T extends undefined
        ? "undefined"
        : "object";
const names: TypeName<string>[] = ["string"];
const another: TypeName<{ a: 1 }> = "object";
console.log(names, another);

// Constraint checks at call sites: reject types that do not qualify.
type RequireString<T> = T extends string ? T : never;
function onlyString<T>(value: RequireString<T>): string {
  return value as string;
}
console.log(onlyString("ok"));
// @ts-expect-error Argument of type '1' is not assignable to parameter of type 'never'.
onlyString(1);
```

```console
$ node conditional-types.ts
yes no yes
[ 'a' ]
all strings not all strings
true text here
c
42 same
43 421
[ 'string' ] object
ok
```

---

[← Previous: Indexed Access Types](47-indexed-access-types.md) · [Contents](../README.md) · [Next: Infer →](49-infer.md)
