# Infer

Inside the `extends` clause of a conditional type, `infer` declares a new type variable that the compiler fills in by pattern matching. It lets you extract a piece of a type: a function's return type, an array's element, a promise's result, or a part of a string.

```ts
// Extract the return type of a function type. If `T` looks like a
// function, name its return type `R` and give it back.
type MyReturnType<T> = T extends (...args: never[]) => infer R ? R : never;

function makeUser() {
  return { id: 1, name: "Ada" };
}
const user: MyReturnType<typeof makeUser> = { id: 2, name: "Grace" };
console.log(user);

// Extract the parameters the same way.
type MyParameters<T> = T extends (...args: infer P) => unknown ? P : never;
type GreetArgs = MyParameters<(name: string, times: number) => void>;
const args: GreetArgs = ["Ada", 3];
console.log(args);

// Extract the element type of an array.
type ElementOf<T> = T extends readonly (infer E)[] ? E : never;
const element: ElementOf<string[]> = "text";
const fromTuple: ElementOf<[number, boolean]> = true; // number | boolean
console.log(element, fromTuple);

// Extract the first and last elements of a tuple.
type First<T extends unknown[]> = T extends [infer F, ...unknown[]] ? F : never;
type Last<T extends unknown[]> = T extends [...unknown[], infer L] ? L : never;
const first: First<[string, number, boolean]> = "a";
const last: Last<[string, number, boolean]> = true;
console.log(first, last);

// Unwrap a promise, even a nested one. The built-in is `Awaited<T>`.
type Unwrap<T> = T extends Promise<infer U> ? Unwrap<U> : T;
const deep: Unwrap<Promise<Promise<number>>> = 7;
const builtIn: Awaited<Promise<Promise<number>>> = 7;
console.log(deep, builtIn);

// Pattern match on object properties.
type PropertyOf<T> = T extends { value: infer V } ? V : never;
const prop: PropertyOf<{ value: Date }> = new Date(0);
console.log(prop.getTime());

// Infer inside template literal types to parse strings.
type Split<S extends string, Sep extends string> = S extends `${infer Head}${Sep}${infer Tail}`
  ? [Head, ...Split<Tail, Sep>]
  : [S];
const parts: Split<"a.b.c", "."> = ["a", "b", "c"];
console.log(parts);

type FileExtension<S extends string> = S extends `${string}.${infer Ext}` ? Ext : "";
const ext: FileExtension<"report.pdf"> = "pdf";
console.log(ext);

// Combining `infer` with a constraint (`infer R extends string`)
// both captures and restricts.
type FirstString<T> = T extends [infer S extends string, ...unknown[]] ? S : never;
const fs: FirstString<["hello", 1]> = "hello";
console.log(fs);

// An `infer` with several candidates in function parameters infers
// an intersection (contravariant position). A rare detail, but it
// explains some surprising errors.
type Contra<T> = T extends { a: (x: infer U) => void; b: (x: infer U) => void } ? U : never;
type Merged = Contra<{ a: (x: { p: 1 }) => void; b: (x: { q: 2 }) => void }>;
const merged: Merged = { p: 1, q: 2 };
console.log(merged);
```

```console
$ node infer.ts
{ id: 2, name: 'Grace' }
[ 'Ada', 3 ]
text true
a true
7 7
0
[ 'a', 'b', 'c' ]
pdf
hello
{ p: 1, q: 2 }
```

---

[← Previous: Conditional Types](48-conditional-types.md) · [Contents](../README.md) · [Next: Mapped Types →](50-mapped-types.md)
