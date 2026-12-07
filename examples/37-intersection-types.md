# Intersection Types

An intersection type `A & B` describes a value that is both an `A` and a `B`, so it has all the properties of each. Where a union says "one of", an intersection says "all of". It is the way to combine object types.

```ts
// Combine small pieces into bigger types.
type Named = { name: string };
type Aged = { age: number };
type Person = Named & Aged;

const ada: Person = { name: "Ada", age: 36 };
console.log(ada);

// The value must satisfy every part.
// @ts-expect-error Type '{ name: string; }' is not assignable to type 'Person'.
const incomplete: Person = { name: "Grace" };

// Intersections are how you add fields to something you were given
// while keeping its type. `T & { id: number }` has everything in `T`
// plus an `id`.
function withId<T extends object>(value: T, id: number): T & { id: number } {
  return { ...value, id };
}
const tagged = withId({ title: "Hello" }, 1);
console.log(tagged.title, tagged.id);

// Intersect more than two types.
type Timestamps = { createdAt: Date; updatedAt: Date };
type Entity = { id: number } & Timestamps & Named;
const entity: Entity = {
  id: 1,
  name: "readme",
  createdAt: new Date(0),
  updatedAt: new Date(0),
};
console.log(entity.name, entity.id);

// Intersecting types with the same property keeps both constraints.
// If the property types cannot both hold, the property becomes `never`.
type A = { value: string };
type B = { value: number };
type Impossible = A & B;
// `value` would have to be `string & number`, which is `never`, so you
// cannot create such an object.
// @ts-expect-error Type 'string' is not assignable to type 'never'.
const impossible: Impossible = { value: "text" };

// Compatible overlaps are fine: `{ id: number } & { id: 1 | 2 }`
// narrows `id` to `1 | 2`.
type Narrowed = { id: number } & { id: 1 | 2 };
const narrowed: Narrowed = { id: 2 };
console.log(narrowed.id);

// Intersection also narrows primitives, which is the basis of branded
// types (see that example).
type NonEmptyString = string & { readonly __nonEmpty: true };
function nonEmpty(text: string): NonEmptyString {
  if (text.length === 0) throw new Error("empty");
  return text as NonEmptyString;
}
console.log(nonEmpty("ok").toUpperCase());

// Intersection of function types gives you overloads.
type Both = ((x: string) => string) & ((x: number) => number);
const both: Both = ((x: string | number) => (typeof x === "string" ? x + x : x * 2)) as Both;
console.log(both("ab"), both(21));

// Unions and intersections distribute. These are equivalent:
type X = (A | B) & Named;
type Y = (A & Named) | (B & Named);
const x: X = { value: "text", name: "n" };
const y: Y = x;
console.log(y);
```

```console
$ node intersection-types.ts
{ name: 'Ada', age: 36 }
Hello 1
readme 1
2
OK
abab 42
{ value: 'text', name: 'n' }
```

---

[← Previous: Union Types](36-union-types.md) · [Contents](../README.md) · [Next: Narrowing →](38-narrowing.md)
