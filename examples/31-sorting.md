# Sorting

`Array.prototype.sort` sorts in place, and with no argument it sorts by converting elements to strings, which is rarely what you want for numbers. Pass a comparison function that returns a negative number, zero, or a positive number. `toSorted` does the same without changing the original array.

```ts
// The default sort compares strings, so 10 sorts before 9.
console.log([10, 9, 1, 100].sort());

// Numbers need a comparator: negative means "a first".
const numbers = [10, 9, 1, 100];
console.log(numbers.toSorted((a, b) => a - b));
console.log(numbers.toSorted((a, b) => b - a));

// `sort` changes the array, `toSorted` returns a sorted copy.
const copy = [...numbers].sort((a, b) => a - b);
console.log(numbers, copy);

// Sort objects by a property.
type Person = { name: string; age: number };
const people: Person[] = [
  { name: "Grace", age: 45 },
  { name: "Ada", age: 36 },
  { name: "Linus", age: 36 },
];
console.log(people.toSorted((a, b) => a.age - b.age).map((p) => p.name));

// Strings: use `localeCompare` for language-aware order. Plain `<`
// puts all capitals before lowercase and accents after "z".
const words = ["banana", "Apple", "cherry", "éclair"];
console.log(words.toSorted());
console.log(words.toSorted((a, b) => a.localeCompare(b)));

// Several keys: fall through to the next comparison when equal.
const byAgeThenName = people.toSorted((a, b) => a.age - b.age || a.name.localeCompare(b.name));
console.log(byAgeThenName.map((p) => `${p.name}:${p.age}`));

// `Intl.Collator` sorts numeric substrings naturally.
const files = ["file10", "file2", "file1"];
const collator = new Intl.Collator("en", { numeric: true });
console.log(files.toSorted(collator.compare));

// Sorting is stable: elements that compare equal keep their order.
console.log(
  [
    { k: 1, v: "a" },
    { k: 0, v: "b" },
    { k: 1, v: "c" },
    { k: 0, v: "d" },
  ]
    .toSorted((x, y) => x.k - y.k)
    .map((x) => x.v),
);

// Sort by a computed key without recomputing it every comparison:
// decorate, sort, undecorate.
const longest = ["pear", "fig", "banana"]
  .map((word) => ({ word, length: word.length }))
  .toSorted((a, b) => b.length - a.length)
  .map(({ word }) => word);
console.log(longest);

// A comparator must be consistent. Subtracting works for finite
// numbers, but use explicit comparisons with possible `NaN`, or with
// values whose difference could overflow.
const bigints = [3n, 1n, 2n];
console.log(bigints.toSorted((a, b) => (a < b ? -1 : a > b ? 1 : 0)));
```

```console
$ node sorting.ts
[ 1, 10, 100, 9 ]
[ 1, 9, 10, 100 ]
[ 100, 10, 9, 1 ]
[ 10, 9, 1, 100 ] [ 1, 9, 10, 100 ]
[ 'Ada', 'Linus', 'Grace' ]
[ 'Apple', 'banana', 'cherry', 'éclair' ]
[ 'Apple', 'banana', 'cherry', 'éclair' ]
[ 'Ada:36', 'Linus:36', 'Grace:45' ]
[ 'file1', 'file2', 'file10' ]
[ 'b', 'd', 'a', 'c' ]
[ 'banana', 'pear', 'fig' ]
[ 1n, 2n, 3n ]
```

---

[← Previous: JSON](30-json.md) · [Contents](../README.md) · [Next: Numbers →](32-numbers.md)
