# Spread

The spread operator `...` expands an iterable or an object in place. Use it to copy and combine arrays and objects without mutating the originals. TypeScript works out the combined type for you.

```ts
// Spread arrays to copy or combine them.
const evens = [2, 4];
const odds = [1, 3];
const all = [...odds, 0, ...evens];
console.log(all);

const copy = [...evens];
copy.push(6);
console.log(evens, copy);

// The element type is the union of everything you spread in.
const mixed = [...["a", "b"], ...[1, 2]];
console.log(mixed);

// Anything iterable can be spread: strings, sets, maps.
console.log([..."hey"]);
console.log([...new Set([1, 1, 2])]);

// Spread objects to copy or merge them. Later properties win.
const defaults = { host: "localhost", port: 80, debug: false };
const overrides = { port: 8080, debug: true };
const config = { ...defaults, ...overrides };
console.log(config);

// Put your override last to change one property immutably.
const user = { name: "Ada", age: 36 };
const older = { ...user, age: user.age + 1 };
console.log(user, older);

// Spread is a shallow copy. Nested objects are shared, not cloned.
const original = { tags: ["a"] };
const shallow = { ...original };
shallow.tags.push("b");
console.log(original.tags);

// Use `structuredClone` for a deep copy.
const deep = structuredClone(original);
deep.tags.push("c");
console.log(original.tags, deep.tags);

// Conditionally include a property. Spreading `false` or
// `undefined` adds nothing.
function makeRequest(body?: string) {
  return { method: "POST", ...(body && { body }) };
}
console.log(makeRequest(), makeRequest("data"));

// Spread has the same shape as rest. Spread builds a value on the
// right side of an expression, and rest collects values on the left.
const [head, ...tail] = [1, 2, 3];
console.log(head, tail);

// Remove a property by destructuring it out.
const { age, ...withoutAge } = user;
console.log(withoutAge, age);

// Spread array arguments into a function call.
console.log(Math.min(...[5, 3, 8]));
```

```console
$ node spread.ts
[ 1, 3, 0, 2, 4 ]
[ 2, 4 ] [ 2, 4, 6 ]
[ 'a', 'b', 1, 2 ]
[ 'h', 'e', 'y' ]
[ 1, 2 ]
{ host: 'localhost', port: 8080, debug: true }
{ name: 'Ada', age: 36 } { name: 'Ada', age: 37 }
[ 'a', 'b' ]
[ 'a', 'b' ] [ 'a', 'b', 'c' ]
{ method: 'POST' } { method: 'POST', body: 'data' }
1 [ 2, 3 ]
{ name: 'Ada' } 36
3
```

---

[← Previous: Destructuring](24-destructuring.md) · [Contents](../README.md) · [Next: Readonly →](26-readonly.md)
