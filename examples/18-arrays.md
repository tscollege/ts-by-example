# Arrays

An array holds an ordered, growable list of values of one type. Write the type as `T[]` or `Array<T>`. The two are identical, and `T[]` is the usual choice. Arrays come with a large toolbox of methods, many of which take callbacks whose parameter types are inferred for you.

```ts
// Create an array with a literal. The type is `number[]`.
const numbers: number[] = [3, 1, 4, 1, 5, 9, 2, 6];

// Length, indexing, and `at`, which accepts negative indexes.
console.log(numbers.length, numbers[0], numbers.at(-1));

// An index past the end gives `undefined`, even though the type says
// `number`. The `noUncheckedIndexedAccess` compiler option makes the
// type `number | undefined` if you want the compiler to catch that.
console.log(numbers[100]);

// Transforming methods return new arrays and leave the original alone.
const doubled = numbers.map((n) => n * 2);
const evens = numbers.filter((n) => n % 2 === 0);
const total = numbers.reduce((sum, n) => sum + n, 0);
console.log(doubled);
console.log(evens, total);

// Searching. `find` returns `number | undefined`.
console.log(numbers.find((n) => n > 4));
console.log(numbers.findIndex((n) => n > 4));
console.log(numbers.includes(9), numbers.indexOf(1));
console.log(numbers.some((n) => n > 8), numbers.every((n) => n > 0));

// `slice` copies a range. The end index is not included.
console.log(numbers.slice(2, 5));

// Some methods change the array in place.
const stack: number[] = [];
stack.push(1, 2, 3);
console.log(stack.pop(), stack);
stack.unshift(0);
console.log(stack.shift(), stack);

// `splice(start, deleteCount, ...items)` removes and inserts in place
// and returns what it removed.
const letters = ["a", "b", "c", "d"];
const removed = letters.splice(1, 2, "X");
console.log(removed, letters);

// The newer copying versions of mutating methods leave the original
// untouched: `toSorted`, `toReversed`, `toSpliced`, and `with`.
const original = [3, 1, 2];
console.log(original.toSorted(), original.toReversed(), original.with(1, 99));
console.log(original);

// Flatten nested arrays, or map and flatten in one step.
console.log([[1, 2], [3], []].flat());
console.log(["a b", "c"].flatMap((s) => s.split(" ")));

// Combine into a string.
console.log(["x", "y", "z"].join("-"));

// Build arrays of a given size.
console.log(Array.from({ length: 4 }, (_, i) => i * i));
console.log(new Array<number>(3).fill(0));

// `Array.isArray` is the safe check for "is this an array".
console.log(Array.isArray(numbers), Array.isArray("nope"));
```

```console
$ node arrays.ts
8 3 6
undefined
[
   6,  2, 8,  2,
  10, 18, 4, 12
]
[ 4, 2, 6 ] 31
5
4
true 1
true true
[ 4, 1, 5 ]
3 [ 1, 2 ]
0 [ 1, 2 ]
[ 'b', 'c' ] [ 'a', 'X', 'd' ]
[ 1, 2, 3 ] [ 2, 1, 3 ] [ 3, 99, 2 ]
[ 3, 1, 2 ]
[ 1, 2, 3 ]
[ 'a', 'b', 'c' ]
x-y-z
[ 0, 1, 4, 9 ]
[ 0, 0, 0 ]
true false
```

---

[← Previous: This](17-this.md) · [Contents](../README.md) · [Next: Tuples →](19-tuples.md)
