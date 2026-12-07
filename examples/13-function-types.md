# Function Types

Functions are values, so they have types. A function type lists the parameters and the return type, like `(a: number, b: number) => number`. You use these types for variables, parameters, and properties, which is how callbacks and higher-order functions are typed.

```ts
// A type alias for a function shape. Parameter names are only
// documentation here. They do not have to match the real function.
type BinaryOp = (a: number, b: number) => number;

const add: BinaryOp = (a, b) => a + b;
const power: BinaryOp = (base, exponent) => base ** exponent;

// Because of the annotation, `a` and `b` get their types from the
// context, so the arrow function does not need annotations.
console.log(add(2, 3), power(2, 10));

// A function that takes a function.
function applyTwice(fn: (n: number) => number, value: number): number {
  return fn(fn(value));
}
console.log(applyTwice((n) => n * 3, 2));

// A function that returns a function.
function multiplier(factor: number): (n: number) => number {
  return (n) => n * factor;
}
const triple = multiplier(3);
console.log(triple(5));

// A table of functions.
const operations: Record<string, BinaryOp> = {
  add,
  power,
  max: Math.max,
};
for (const [name, op] of Object.entries(operations)) {
  console.log(name, op(2, 5));
}

// A callback typed as returning `void` may be given a function that
// returns something. The result is just ignored. This is why `push`,
// which returns a number, is fine for `forEach`.
const seen: number[] = [];
[1, 2, 3].forEach((n) => seen.push(n));
console.log(seen);

// Function types can describe a function that also has properties,
// using call signature syntax in an interface.
interface Formatter {
  (value: number): string;
  locale: string;
}
const money: Formatter = Object.assign((value: number) => `$${value.toFixed(2)}`, {
  locale: "en-US",
});
console.log(money(1234.5), money.locale);

// A constructor type describes something you can call with `new`.
type Factory<T> = new (name: string) => T;
function create<T>(Class: Factory<T>, name: string): T {
  return new Class(name);
}
const error = create(Error, "something broke");
console.log(error.message);

// Utility types extract pieces of a function's type.
function connect(host: string, port: number): { host: string; port: number } {
  return { host, port };
}
type ConnectArgs = Parameters<typeof connect>;
type Connection = ReturnType<typeof connect>;
const args: ConnectArgs = ["localhost", 8080];
const connection: Connection = connect(...args);
console.log(connection);
```

```console
$ node function-types.ts
5 1024
18
15
add 7
power 32
max 5
[ 1, 2, 3 ]
$1234.50 en-US
something broke
{ host: 'localhost', port: 8080 }
```

---

[← Previous: Rest Parameters](12-rest-parameters.md) · [Contents](../README.md) · [Next: Function Overloads →](14-function-overloads.md)
