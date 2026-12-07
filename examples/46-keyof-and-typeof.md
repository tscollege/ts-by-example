# Keyof and Typeof

Two type operators let you derive types from other things instead of writing them twice. `keyof T` produces a union of the property names of `T`. The type-level `typeof value` produces the type of a value. This `typeof` is different from the runtime `typeof` operator: it appears where a type is expected.

```ts
// `keyof` gives the union of an object type's keys.
type User = { id: number; name: string; email: string };
type UserKey = keyof User; // "id" | "name" | "email"

function printField(user: User, key: UserKey): void {
  console.log(key, "=", user[key]);
}
const ada: User = { id: 1, name: "Ada", email: "ada@example.com" };
printField(ada, "name");
// @ts-expect-error Argument of type '"age"' is not assignable to parameter of type 'keyof User'.
printField(ada, "age");

// A list of valid keys, checked against the type.
const keys: UserKey[] = ["id", "name", "email"];
console.log(keys);

// `typeof` in a type position takes the type of an existing value.
const defaults = { host: "localhost", port: 8080, tls: false };
type Settings = typeof defaults; // { host: string; port: number; tls: boolean }

function connect(overrides: Partial<Settings>): Settings {
  return { ...defaults, ...overrides };
}
console.log(connect({ port: 9090 }));

// Combine them. `keyof typeof` lists the keys of a value.
const colors = { red: "#f00", green: "#0f0", blue: "#00f" };
type ColorName = keyof typeof colors; // "red" | "green" | "blue"

function hex(name: ColorName): string {
  return colors[name];
}
console.log(hex("green"));

// With `as const`, values become types as well. This is the usual
// enum replacement: one object that is both data and a type.
const Direction = {
  Up: "UP",
  Down: "DOWN",
} as const;
type Direction = (typeof Direction)[keyof typeof Direction]; // "UP" | "DOWN"

function move(direction: Direction): string {
  return `moving ${direction.toLowerCase()}`;
}
console.log(move(Direction.Up), move("DOWN"));

// `typeof` works with functions, and with `ReturnType` and `Parameters`
// you can describe what a function takes and gives.
function createUser(name: string, admin = false) {
  return { name, admin, createdAt: new Date(0) };
}
type NewUser = ReturnType<typeof createUser>;
type CreateArgs = Parameters<typeof createUser>;
const args: CreateArgs = ["Grace", true];
const created: NewUser = createUser(...args);
console.log(created.name, created.admin);

// `keyof` of an array type includes numeric keys and array methods,
// so usually you want `number` instead. Index types are the next example.
type ArrayKeys = keyof string[]; // number | "length" | "push" | ...
const k: ArrayKeys = 0;
console.log(k);

// A `keyof` of a type with an index signature is `string | number`.
type Dict = { [key: string]: boolean };
const dictKey: keyof Dict = 42; // numbers are allowed as keys too
console.log(dictKey);

// The runtime `typeof` is a different thing, and it is useful in
// narrowing.
const value: unknown = 5;
if (typeof value === "number") {
  console.log("a number");
}
```

```console
$ node keyof-and-typeof.ts
name = Ada
age = undefined
[ 'id', 'name', 'email' ]
{ host: 'localhost', port: 9090, tls: false }
#0f0
moving up moving down
Grace true
0
42
a number
```

---

[← Previous: Generic Constraints](45-generic-constraints.md) · [Contents](../README.md) · [Next: Indexed Access Types →](47-indexed-access-types.md)
