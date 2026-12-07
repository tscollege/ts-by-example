# If/Else

Branching with `if` and `else` works as in JavaScript, with parentheses around the condition and no `then` keyword. TypeScript adds something important: inside a branch the compiler remembers what the condition proved, and narrows the types of your variables to match.

```ts
// A basic if/else. The condition does not have to be a boolean,
// but it usually should be.
const n = 7;
if (n % 2 === 0) {
  console.log(n, "is even");
} else {
  console.log(n, "is odd");
}

// Chain conditions with `else if`.
function classify(score: number): string {
  if (score >= 90) {
    return "A";
  } else if (score >= 80) {
    return "B";
  } else {
    return "C or lower";
  }
}
console.log(classify(95), classify(85), classify(40));

// Always compare with `===` and `!==`. The loose `==` operator
// converts types first and has surprising results.
function same(a: unknown, b: unknown) {
  return [a === b, a == b];
}
console.log(same(0, "0"));

// Falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`,
// `undefined` and `NaN`. Everything else is truthy, including
// empty arrays and objects.
for (const value of [0, "", null, [], {}, "0"]) {
  console.log(JSON.stringify(value), value ? "truthy" : "falsy");
}

// Narrowing: inside the `if`, `input` is known to be a `string`,
// so `toUpperCase` is allowed. Outside it, `input` is still
// `string | undefined`.
function shout(input: string | undefined): string {
  if (input) {
    return input.toUpperCase() + "!";
  }
  return "(nothing)";
}
console.log(shout("hey"), shout(undefined));

// The conditional (ternary) operator is an expression.
const label = n > 5 ? "big" : "small";
console.log(label);

// `??` picks a fallback only for `null` and `undefined`, while `||`
// picks it for every falsy value. Prefer `??` for defaults.
const count = 0;
console.log(count || 10, count ?? 10);

// `?.` stops and gives `undefined` if the left side is `null` or
// `undefined`.
const user: { name: string; address?: { city: string } } = { name: "Ada" };
console.log(user.address?.city ?? "unknown city");
```

```console
$ node if-else.ts
7 is odd
A B C or lower
[ false, true ]
0 falsy
"" falsy
null falsy
[] truthy
{} truthy
"0" truthy
HEY! (nothing)
big
10 0
unknown city
```

---

[← Previous: Literal Types](05-literal-types.md) · [Contents](../README.md) · [Next: Switch →](07-switch.md)
