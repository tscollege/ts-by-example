# Sets

A `Set<T>` holds unique values in insertion order. It is the right tool for removing duplicates and for fast membership tests. Modern JavaScript also has built-in set algebra: union, intersection, difference, and subset checks.

```ts
// Create a set from an iterable. Duplicates disappear.
const tags = new Set(["ts", "js", "ts", "go"]);
console.log(tags, tags.size);

// `add` returns the set, `delete` returns whether something was removed.
tags.add("rust").add("ts");
console.log(tags.delete("go"), tags.delete("python"));
console.log(tags.has("rust"), tags.has("go"));

// Iterate in insertion order, or turn the set into an array.
for (const tag of tags) {
  console.log(tag);
}
console.log([...tags]);

// The classic use: remove duplicates from an array.
const unique = [...new Set([3, 1, 3, 2, 1])];
console.log(unique);

// Values are compared with "same value zero" equality. Primitives
// compare by value, objects by identity, and `NaN` equals itself.
const mixed = new Set<unknown>([1, 1, "1", NaN, NaN, {}, {}]);
console.log(mixed.size);

// Set algebra with the built-in methods.
const frontend = new Set(["html", "css", "ts"]);
const backend = new Set(["sql", "ts", "go"]);

console.log(frontend.union(backend));
console.log(frontend.intersection(backend));
console.log(frontend.difference(backend));
console.log(frontend.symmetricDifference(backend));

// Relationship checks return booleans.
const web = new Set(["ts"]);
console.log(web.isSubsetOf(frontend), frontend.isSupersetOf(web));
console.log(frontend.isDisjointFrom(new Set(["sql"])));

// A set of objects keeps references, so equal-looking objects are
// separate entries. Use a primitive key (such as an id) to dedupe by value.
const people = [
  { id: 1, name: "Ada" },
  { id: 2, name: "Grace" },
  { id: 1, name: "Ada" },
];
const seen = new Set<number>();
const deduped = people.filter((p) => {
  if (seen.has(p.id)) return false;
  seen.add(p.id);
  return true;
});
console.log(deduped);
```

```console
$ node sets.ts
Set(3) { 'ts', 'js', 'go' } 3
true false
true false
ts
js
rust
[ 'ts', 'js', 'rust' ]
[ 3, 1, 2 ]
5
Set(5) { 'html', 'css', 'ts', 'sql', 'go' }
Set(1) { 'ts' }
Set(2) { 'html', 'css' }
Set(4) { 'html', 'css', 'sql', 'go' }
true true
true
[ { id: 1, name: 'Ada' }, { id: 2, name: 'Grace' } ]
```

---

[← Previous: Maps](22-maps.md) · [Contents](../README.md) · [Next: Destructuring →](24-destructuring.md)
