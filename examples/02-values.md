# Values

TypeScript has the same runtime values as JavaScript: strings, numbers, bigints, booleans, symbols, `null`, `undefined`, and objects. Each primitive has a matching type, and you can ask for the runtime kind of a value with `typeof`. Here are a few basic values and the operations on them.

```ts
// Strings can be added together. Use single quotes, double quotes,
// or backticks. Backticks allow interpolation, covered later.
console.log("type" + "script");

// `number` is a 64-bit float. There is no separate integer type, so
// `1`, `1.5`, `-3e8`, and `0xff` are all numbers.
console.log("1 + 1 =", 1 + 1);
console.log("7.0 / 3.0 =", 7.0 / 3.0);

// Floating point arithmetic is inexact. This is true in every
// language that uses IEEE 754 doubles.
console.log(0.1 + 0.2);

// `bigint` holds integers of any size. Literals end in `n`.
// `bigint` and `number` cannot be mixed in one expression.
console.log(2n ** 100n);

// Booleans, with the usual logical operators.
console.log(true && false);
console.log(true || false);
console.log(!true);

// `null` and `undefined` both mean "no value". `undefined` is what
// you get for a missing property or an unassigned variable. `null` is
// an explicit "nothing here".
console.log(null, undefined);

// A `symbol` is a unique value, often used as a property key.
const id = Symbol("id");
console.log(id.description);

// `typeof` reports the runtime kind of a value as a string.
console.log(typeof "a", typeof 1, typeof 1n, typeof true);
console.log(typeof id, typeof undefined, typeof {});

// Famous quirk: `typeof null` is "object". It is a historical
// mistake that cannot be fixed without breaking the web.
console.log(typeof null);
```

```console
$ node values.ts
typescript
1 + 1 = 2
7.0 / 3.0 = 2.3333333333333335
0.30000000000000004
1267650600228229401496703205376n
false
true
false
null undefined
id
string number bigint boolean
symbol undefined object
object
```

---

[← Previous: Hello World](01-hello-world.md) · [Contents](../README.md) · [Next: Variables →](03-variables.md)
