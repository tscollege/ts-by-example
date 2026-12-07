# Branded Types

TypeScript is structural: two types with the same shape are interchangeable. Usually that is what you want, but it means a user id and an order id, both numbers, can be swapped by mistake without any error. A brand adds a phantom tag that exists only for the compiler, so that otherwise identical types become distinct.

```ts
// A unique symbol key to hold the brand. `declare` means "this exists
// only for the type system", so nothing is emitted for it.
declare const brand: unique symbol;

type Brand<T, Name extends string> = T & { readonly [brand]: Name };

type UserId = Brand<number, "UserId">;
type OrderId = Brand<number, "OrderId">;

// The only way to make a branded value is through a function that
// does the assertion. The cast `as` is the one place we vouch for it.
function userId(value: number): UserId {
  return value as UserId;
}
function orderId(value: number): OrderId {
  return value as OrderId;
}

function loadUser(id: UserId): string {
  return `user #${id}`;
}

const u = userId(1);
const o = orderId(1);
console.log(loadUser(u));

// Mixing them up is now a compile error, though both are numbers.
// @ts-expect-error Argument of type 'OrderId' is not assignable to parameter of type 'UserId'.
loadUser(o);
// @ts-expect-error Argument of type 'number' is not assignable to parameter of type 'UserId'.
loadUser(1);

// A branded value is still its base type, so arithmetic and methods
// work as before.
console.log(u + 1, u.toFixed(2));

// Brands pair well with validation: a branded type is proof that a
// check happened, so downstream code does not repeat it.
type Email = Brand<string, "Email">;

function parseEmail(input: string): Email | undefined {
  return /^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(input) ? (input as Email) : undefined;
}

function sendWelcome(to: Email): string {
  return `welcome sent to ${to}`;
}

const email = parseEmail("ada@example.com");
if (email) {
  console.log(sendWelcome(email));
}
console.log(parseEmail("nope"));
// @ts-expect-error Argument of type 'string' is not assignable to parameter of type 'Email'.
sendWelcome("unchecked@example.com");

// Units are a classic case.
type Meters = Brand<number, "Meters">;
type Feet = Brand<number, "Feet">;

const meters = (n: number) => n as Meters;
const feet = (n: number) => n as Feet;
const toMeters = (f: Feet): Meters => meters(f * 0.3048);

console.log(toMeters(feet(100)).toFixed(1));

// The brand does not exist at runtime. Compiled code only sees numbers.
console.log(typeof u, typeof toMeters(feet(1)));
```

```console
$ node branded-types.ts
user #1
2 1.00
welcome sent to ada@example.com
undefined
30.5
number number
```

---

[← Previous: Satisfies](53-satisfies.md) · [Contents](../README.md) · [Next: Enums →](55-enums.md)
