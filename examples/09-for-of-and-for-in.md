# For Of and For In

`for...of` walks over the values of anything iterable: arrays, strings, maps, sets, and generators. `for...in` walks over the enumerable property names of an object. In modern code you will use `for...of` far more often.

```ts
// `for...of` gives you each element, with the right type.
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
  console.log(fruit.toUpperCase());
}

// Use `entries()` when you also need the index.
for (const [index, fruit] of fruits.entries()) {
  console.log(index, fruit);
}

// Strings are iterable by Unicode code point, so an emoji is one
// element, not two.
for (const char of "a😀b") {
  console.log(char);
}

// Maps yield `[key, value]` pairs, which you can destructure.
const ages = new Map([
  ["ada", 36],
  ["grace", 45],
]);
for (const [name, age] of ages) {
  console.log(name, age);
}

// `for...in` yields property names as strings. For an array that
// means "0", "1", ... and also any extra properties, so avoid it for
// arrays.
const point = { x: 1, y: 2 };
for (const key in point) {
  // `key` is typed `string`, not `"x" | "y"`, because objects may
  // have more properties than their type says. We have to say so
  // explicitly to index the object.
  console.log(key, point[key as keyof typeof point]);
}

// Usually `Object.entries` is a better choice. It gives typed
// `[string, value]` pairs and ignores inherited properties.
for (const [key, value] of Object.entries(point)) {
  console.log(key, value);
}

// `for...in` on an array is a trap: the keys are strings.
for (const key in ["a", "b"]) {
  console.log(typeof key, key);
}

// `break` and `continue` work in both kinds of loop.
for (const n of [1, 2, 3, 4, 5, 6]) {
  if (n === 5) break;
  if (n % 2) continue;
  console.log("even", n);
}
```

```console
$ node for-of-and-for-in.ts
APPLE
BANANA
CHERRY
0 apple
1 banana
2 cherry
a
😀
b
ada 36
grace 45
x 1
y 2
x 1
y 2
string 0
string 1
even 2
even 4
```

---

[← Previous: For](08-for.md) · [Contents](../README.md) · [Next: Functions →](10-functions.md)
