# For

`for` is the basic looping construct. JavaScript has the classic three-part `for`, `while`, `do...while`, and the iterator-based `for...of` covered in the next example.

```ts
// The most common form: initializer, condition, step.
for (let i = 0; i < 3; i++) {
  console.log("i =", i);
}

// A `while` loop only has a condition.
let n = 1;
while (n < 100) {
  n *= 3;
}
console.log("n =", n);

// `do...while` always runs the body at least once.
let tries = 0;
do {
  tries++;
} while (tries < 3);
console.log("tries =", tries);

// `break` leaves the loop, `continue` skips to the next iteration.
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue;
  if (i > 7) break;
  console.log("odd", i);
}

// A label lets `break` or `continue` target an outer loop.
outer: for (let row = 0; row < 3; row++) {
  for (let col = 0; col < 3; col++) {
    if (col === 2) continue outer;
    if (row === 2) break outer;
    console.log(`(${row}, ${col})`);
  }
}

// A loop with no condition runs until you `break` out of it.
let count = 0;
for (;;) {
  if (++count === 5) break;
}
console.log("count =", count);

// `let` in the loop header creates a fresh binding for every
// iteration, so closures capture the value you expect.
const callbacks: (() => number)[] = [];
for (let i = 0; i < 3; i++) {
  callbacks.push(() => i);
}
console.log(callbacks.map((f) => f()));

// To loop a fixed number of times without an index variable, or to
// build a range, use `Array.from`.
const range = Array.from({ length: 5 }, (_, i) => i * 10);
console.log(range);
```

```console
$ node for.ts
i = 0
i = 1
i = 2
n = 243
tries = 3
odd 1
odd 3
odd 5
odd 7
(0, 0)
(0, 1)
(1, 0)
(1, 1)
count = 5
[ 0, 1, 2 ]
[ 0, 10, 20, 30, 40 ]
```

---

[← Previous: Switch](07-switch.md) · [Contents](../README.md) · [Next: For Of and For In →](09-for-of-and-for-in.md)
