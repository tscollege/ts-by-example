# Numbers

JavaScript has two numeric types: `number`, a 64-bit IEEE 754 float, and `bigint`, an integer of any size. Most numeric code is about parsing text into numbers, rounding, and avoiding floating point surprises.

```ts
// Integers and floats are both `number`. Underscores group digits.
const million = 1_000_000;
console.log(million, 0xff, 0b1010, 0o17, 1.5e3);

// Special values.
console.log(1 / 0, -1 / 0, 0 / 0);
console.log(Number.MAX_SAFE_INTEGER, Number.EPSILON > 0);

// Integers are exact only up to 2^53 - 1.
console.log(Number.MAX_SAFE_INTEGER + 2 === Number.MAX_SAFE_INTEGER + 1);

// Parsing text. `Number` is strict, `parseInt` and `parseFloat` read
// a prefix and ignore the rest.
console.log(Number("42"), Number("4 2"), Number(""), Number("0x1f"));
console.log(parseInt("42px", 10), parseFloat("3.14abc"), parseInt("ff", 16));

// `NaN` is not equal to anything, including itself.
// Use `Number.isNaN`, not `=== NaN`.
const bad = Number("oops");
console.log(bad === bad, Number.isNaN(bad));

// Checks.
console.log(Number.isInteger(5), Number.isInteger(5.5), Number.isFinite(1 / 0));
console.log(Number.isSafeInteger(2 ** 53));

// Rounding.
console.log(Math.round(2.5), Math.round(-2.5), Math.floor(-1.5), Math.ceil(1.2), Math.trunc(-1.9));
console.log((1.005).toFixed(2), Math.round(1.005 * 100) / 100);

// Remainder keeps the sign of the dividend. For a true modulo,
// add the divisor and take the remainder again.
console.log(-7 % 3, ((-7 % 3) + 3) % 3);

// Common math functions.
console.log(Math.max(1, 5, 3), Math.min(1, 5, 3), Math.abs(-4), Math.sqrt(16), 2 ** 8);
console.log(Math.hypot(3, 4), Math.sign(-9));

// Convert to text in other bases.
console.log((255).toString(2), (255).toString(16), (0.5).toString(2));

// Compare floats with a tolerance, never `===`.
const nearlyEqual = (a: number, b: number) => Math.abs(a - b) < Number.EPSILON * Math.max(1, Math.abs(a), Math.abs(b));
console.log(0.1 + 0.2 === 0.3, nearlyEqual(0.1 + 0.2, 0.3));

// `bigint` is exact for integers of any size. It never mixes with
// `number` unless you convert explicitly.
const huge = 2n ** 64n;
console.log(huge, huge + 1n, typeof huge);
try {
  // @ts-expect-error Operator '+' cannot be applied to types 'bigint' and '1'.
  huge + 1;
} catch (error) {
  console.log(error instanceof TypeError ? "cannot mix bigint and number" : error);
}
console.log(BigInt(10) * 3n, Number(huge), BigInt.asUintN(8, 257n));

// Division of bigints truncates.
console.log(7n / 2n, 7n % 2n);
```

```console
$ node numbers.ts
1000000 255 10 15 1500
Infinity -Infinity NaN
9007199254740991 true
true
42 NaN 0 31
42 3.14 255
false true
true false false
false
3 -2 -2 2 -1
1.00 1
-1 2
5 1 4 4 256
5 -1
11111111 ff 0.1
false true
18446744073709551616n 18446744073709551617n bigint
cannot mix bigint and number
30n 18446744073709552000 1n
3n 1n
```

---

[← Previous: Sorting](31-sorting.md) · [Contents](../README.md) · [Next: Time →](33-time.md)
