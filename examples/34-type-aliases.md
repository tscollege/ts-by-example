# Type Aliases

A type alias gives a name to any type, using `type Name = ...`. Aliases do not create new types. They are just names, which makes them handy for unions, tuples, function signatures, and for shortening long types.

```ts
// Name a primitive or a union.
type ID = string | number;
type Status = "idle" | "loading" | "done" | "failed";

// Name an object shape.
type User = {
  id: ID;
  name: string;
  status: Status;
};

// Name a function signature.
type Predicate<T> = (value: T) => boolean;

// Name a tuple.
type Point = [x: number, y: number];

const user: User = { id: 7, name: "Ada", status: "idle" };
const isAdult: Predicate<number> = (age) => age >= 18;
const origin: Point = [0, 0];
console.log(user, isAdult(20), origin);

// Aliases can take type parameters, like functions take parameters.
type Pair<A, B = A> = [first: A, second: B];
const names: Pair<string> = ["Ada", "Grace"];
const mixed: Pair<string, number> = ["Ada", 36];
console.log(names, mixed);

// An alias is another name for the same type, not a new type. Anything
// that fits the shape fits the alias.
type Meters = number;
type Seconds = number;
const distance: Meters = 100;
const time: Seconds = distance; // allowed, they are both `number`
console.log(time);
// See Branded Types for a way to make them distinct.

// Aliases can refer to themselves, for recursive data.
type Json = string | number | boolean | null | Json[] | { [key: string]: Json };
const data: Json = { name: "Ada", tags: ["a", "b"], nested: { ok: true, none: null } };
console.log(data);

// Build new aliases from existing ones.
type PublicUser = Pick<User, "id" | "name">;
type UserWithEmail = User & { email: string };
const pub: PublicUser = { id: 1, name: "Grace" };
const withEmail: UserWithEmail = { ...user, email: "ada@example.com" };
console.log(pub, withEmail.email);

// `typeof` turns a value into its type, so you do not need to repeat it.
const defaults = { retries: 3, verbose: false };
type Options = typeof defaults;
const custom: Options = { retries: 5, verbose: true };
console.log(custom);

// An alias cannot be declared twice, unlike an interface.
// @ts-expect-error Duplicate identifier 'Duplicate'.
type Duplicate = string;
// @ts-expect-error Duplicate identifier 'Duplicate'.
type Duplicate = number;
```

```console
$ node type-aliases.ts
{ id: 7, name: 'Ada', status: 'idle' } true [ 0, 0 ]
[ 'Ada', 'Grace' ] [ 'Ada', 36 ]
100
{ name: 'Ada', tags: [ 'a', 'b' ], nested: { ok: true, none: null } }
{ id: 1, name: 'Grace' } ada@example.com
{ retries: 5, verbose: true }
```

Type aliases and [interfaces](35-interfaces.md) overlap a lot. Use whichever your team prefers for plain object shapes. Reach for an alias when you need a union, a tuple, a mapped type, or any name for a non-object type.

---

[← Previous: Time](33-time.md) · [Contents](../README.md) · [Next: Interfaces →](35-interfaces.md)
