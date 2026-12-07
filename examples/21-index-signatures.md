# Index Signatures

When you do not know the property names in advance, such as a dictionary of scores keyed by player, describe the object with an index signature: any number of properties with a given key type and value type. `Record<K, V>` is a shorter way to write the same idea.

```ts
// Any string key maps to a number.
const scores: { [player: string]: number } = {};
scores["ada"] = 100;
scores.grace = 95;
console.log(scores);

// `Record<string, number>` means the same thing.
const ages: Record<string, number> = { ada: 36, grace: 45 };
for (const [name, age] of Object.entries(ages)) {
  console.log(name, age);
}

// Reading a missing key gives `undefined` at runtime, but the type
// says `number`. This is the price of index signatures.
// Compile with `noUncheckedIndexedAccess` to get `number | undefined`,
// or check for the key yourself.
const missing = ages["nobody"];
console.log(missing);
console.log("nobody" in ages, Object.hasOwn(ages, "ada"));

// Combine named properties with an index signature. Named properties
// must be compatible with the index signature's value type.
type Headers = {
  "content-type": string;
  [name: string]: string;
};
const headers: Headers = { "content-type": "text/plain", "x-trace": "abc123" };
console.log(headers);

// The key type may be a union of literals. `Record` with a literal
// union demands that every key is present.
type Level = "low" | "medium" | "high";
const weights: Record<Level, number> = { low: 1, medium: 5, high: 10 };
console.log(weights.high);

// @ts-expect-error Property 'high' is missing in type '{ low: number; medium: number; }' but required in type 'Record<Level, number>'.
const incomplete: Record<Level, number> = { low: 1, medium: 5 };

// Use `Partial<Record<...>>` when keys are allowed to be absent.
const some: Partial<Record<Level, number>> = { low: 1 };
console.log(some.medium);

// Template literal patterns restrict which string keys fit.
type DataAttributes = { [attr: `data-${string}`]: string };
const attrs: DataAttributes = { "data-id": "7", "data-role": "admin" };
console.log(attrs);

// @ts-expect-error Object literal may only specify known properties, and 'id' does not exist in type 'DataAttributes'.
const bad: DataAttributes = { id: "7" };

// A caveat: a plain object inherits keys such as `toString`, and keys
// like "__proto__" are special. For arbitrary keys at runtime, a `Map`
// is safer. See the next examples.
const counts: Record<string, number> = {};
console.log("toString" in counts, Object.hasOwn(counts, "toString"));
```

```console
$ node index-signatures.ts
{ ada: 100, grace: 95 }
ada 36
grace 45
undefined
false true
{ 'content-type': 'text/plain', 'x-trace': 'abc123' }
10
undefined
{ 'data-id': '7', 'data-role': 'admin' }
true false
```

---

[← Previous: Objects](20-objects.md) · [Contents](../README.md) · [Next: Maps →](22-maps.md)
