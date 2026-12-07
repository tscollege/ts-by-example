# Indexed Access Types

An indexed access type looks up the type of a property, the way an expression looks up its value: `User["name"]`. With a union of keys, `keyof`, or `number` (for arrays), it extracts exactly the part of a type you need without repeating it.

```ts
type User = {
  id: number;
  name: string;
  address: { city: string; zip: string };
  tags: string[];
  role: "admin" | "member";
};

// Look up one property.
type UserName = User["name"]; // string
type Address = User["address"]; // { city: string; zip: string }

// Look up a nested property by chaining.
type City = User["address"]["city"]; // string

// A union of keys gives a union of their types.
type IdOrName = User["id" | "name"]; // string | number

// `keyof` gives the union of every property's type.
type AnyValue = User[keyof User];

// `T[number]` is the element type of an array or tuple.
type Tag = User["tags"][number]; // string

// Use these types for variables and parameters.
const name: UserName = "Ada";
const city: City = "London";
const tag: Tag = "dev";
const role: User["role"] = "admin";
console.log(name, city, tag, role);

// The same technique extracts the element type of any array.
const fruits = ["apple", "banana", "cherry"] as const;
type Fruit = (typeof fruits)[number]; // "apple" | "banana" | "cherry"
const f: Fruit = "banana";
console.log(f);

// On a tuple, index with a number literal.
type Entry = [id: number, label: string, active: boolean];
type Label = Entry[1]; // string
type EntryItem = Entry[number]; // number | string | boolean
const label: Label = "ok";
const item: EntryItem = true;
console.log(label, item);

// Indexed access types keep your code in sync with the source. If
// `User.id` becomes a string later, every place using `User["id"]`
// follows automatically.
function findById(users: User[], id: User["id"]): User | undefined {
  return users.find((user) => user.id === id);
}
const users: User[] = [
  { id: 1, name: "Ada", address: { city: "London", zip: "N1" }, tags: [], role: "admin" },
];
console.log(findById(users, 1)?.name);

// A generic helper that returns the property type.
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}
console.log(pluck(users, "name"), pluck(users, "role"));

// Looking up a key that does not exist is an error.
// @ts-expect-error Property 'email' does not exist on type 'User'.
type Email = User["email"];

// Distinguish the type-level lookup from a value-level lookup: types
// use `T["key"]`, never `T.key`.
```

```console
$ node indexed-access-types.ts
Ada London dev admin
banana
ok true
Ada
[ 'Ada' ] [ 'admin' ]
```

---

[← Previous: Keyof and Typeof](46-keyof-and-typeof.md) · [Contents](../README.md) · [Next: Conditional Types →](48-conditional-types.md)
