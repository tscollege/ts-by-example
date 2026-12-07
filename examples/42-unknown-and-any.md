# Unknown and Any

`any` and `unknown` are the two "could be anything" types, and the difference between them matters a great deal. `any` switches the type checker off for a value. `unknown` accepts any value too, but forces you to check what it is before you use it. Prefer `unknown`.

```ts
// `any` allows everything. The compiler checks nothing about `loose`,
// so mistakes show up at runtime, if at all.
let loose: any = "hello";
loose = 42;
console.log(loose.toFixed(1));

function breaks(value: any) {
  return value.nonexistent.property; // no compile error, crashes at runtime
}
try {
  breaks({});
} catch (error) {
  console.log(error instanceof TypeError ? "any hid a bug" : error);
}

// `unknown` accepts every value, but you cannot do anything with it
// until you narrow it.
let careful: unknown = "hello";
careful = 42;

// @ts-expect-error 'careful' is of type 'unknown'.
careful.toFixed(1);

if (typeof careful === "number") {
  console.log(careful.toFixed(1)); // narrowed to number
}

// Use `unknown` for values whose type you really cannot know: parsed
// JSON, messages from outside, and caught errors.
function describe(value: unknown): string {
  if (typeof value === "string") return `string "${value}"`;
  if (typeof value === "number") return `number ${value}`;
  if (Array.isArray(value)) return `array of ${value.length}`;
  if (value === null) return "null";
  if (typeof value === "object") return "object";
  return typeof value;
}
console.log(describe("a"), describe(2), describe([1, 2]), describe(null), describe({}), describe(undefined));

// Caught errors are `unknown`, because anything can be thrown in
// JavaScript, even a string. Check before you read `.message`.
try {
  throw "just a string";
} catch (error) {
  if (error instanceof Error) {
    console.log(error.message);
  } else {
    console.log("not an Error:", error);
  }
}

// `JSON.parse` returns `any`. Annotating the result as `unknown`
// immediately turns that unchecked `any` into a checked value.
const risky = JSON.parse('{"count": 3}');
const safe: unknown = JSON.parse('{"count": 3}');
console.log(risky.count + 1); // compiles even if `count` does not exist
if (typeof safe === "object" && safe !== null && "count" in safe) {
  console.log(safe.count);
}

// `unknown` is the top type: every type is assignable to it, and it is
// only assignable to `unknown` and `any`.
const values: unknown[] = [1, "a", null, {}];
// @ts-expect-error Type 'unknown' is not assignable to type 'string'.
const text: string = values[0];
console.log(values.length, text);

// A type assertion lets you override the compiler, which makes it
// as unsafe as `any`. Use it sparingly, and prefer a type guard.
const trusted = safe as { count: number };
console.log(trusted.count);

// Where `any` is acceptable: quick prototypes, and a few hard-to-type
// generic helpers. `noImplicitAny`, part of `strict`, stops it from
// sneaking in through missing annotations.
// @ts-expect-error Parameter 'x' implicitly has an 'any' type.
function implicit(x) {
  return x;
}
console.log(implicit(1));
```

```console
$ node unknown-and-any.ts
42.0
any hid a bug
42.0
string "a" number 2 array of 2 null object undefined
not an Error: just a string
4
3
4 1
3
1
```

---

[← Previous: Assertion Functions](41-assertion-functions.md) · [Contents](../README.md) · [Next: Never and Exhaustiveness →](43-never-and-exhaustiveness.md)
