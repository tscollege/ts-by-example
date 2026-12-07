# Mapped Types

A mapped type builds a new object type by looping over the keys of another type: `{ [K in keyof T]: ... }`. You can change each property's type, add or remove `readonly` and `?`, and even rename the keys. `Partial`, `Required`, `Readonly`, `Pick` and `Record` are all mapped types.

```ts
type User = { id: number; name: string; email?: string };

// Copy a type, making every property a boolean flag.
type Flags<T> = { [K in keyof T]: boolean };
const dirty: Flags<User> = { id: false, name: true, email: false };
console.log(dirty);

// Modifiers: `readonly` and `?` can be added, and removed with `-`.
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

const full: MyRequired<User> = { id: 1, name: "Ada", email: "ada@example.com" };
const patch: MyPartial<User> = { name: "Grace" };
const frozen: MyReadonly<User> = { id: 1, name: "Ada" };
// @ts-expect-error Cannot assign to 'name' because it is a read-only property.
frozen.name = "Bob";
const editable: Mutable<MyReadonly<User>> = { id: 1, name: "Ada" };
editable.name = "Edited";
console.log(full, patch, editable);

// Rename keys with `as`. This turns `name` into `getName`.
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
const getters: Getters<{ name: string; age: number }> = {
  getName: () => "Ada",
  getAge: () => 36,
};
console.log(getters.getName(), getters.getAge());

// Filter keys by remapping them to `never`. This keeps only the
// properties whose value is a string.
type StringProps<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};
const strings: StringProps<{ id: number; name: string; email: string }> = {
  name: "Ada",
  email: "ada@example.com",
};
console.log(strings);

// Map over a union of literals to build an object type. This is
// how `Record<K, V>` is defined.
type MyRecord<K extends string, V> = { [P in K]: V };
const scores: MyRecord<"math" | "art", number> = { math: 90, art: 85 };
console.log(scores);

// A mapped type over a union of tagged objects, for example to build
// handler tables keyed by an event's `type`.
type Event = { type: "click"; x: number } | { type: "key"; code: string };
type Handlers = { [E in Event as E["type"]]: (event: E) => void };
const handlers: Handlers = {
  click: (event) => console.log("click at", event.x),
  key: (event) => console.log("key", event.code),
};
handlers.click({ type: "click", x: 5 });
handlers.key({ type: "key", code: "Enter" });

// Mapped types over tuples and arrays keep them as tuples.
type Stringify<T> = { [K in keyof T]: string };
const tuple: Stringify<[number, boolean]> = ["1", "true"];
console.log(tuple);

// A typical real-world helper: a function that returns an object
// with each field wrapped in a getter/setter pair.
type Observable<T> = { [K in keyof T]: { get(): T[K]; set(value: T[K]): void } };
function observe<T extends object>(initial: T): Observable<T> {
  const state = { ...initial };
  const result = {} as Observable<T>;
  for (const key of Object.keys(state) as (keyof T)[]) {
    result[key] = {
      get: () => state[key],
      set: (value) => {
        state[key] = value;
      },
    };
  }
  return result;
}
const point = observe({ x: 1, y: 2 });
point.x.set(10);
console.log(point.x.get(), point.y.get());
```

```console
$ node mapped-types.ts
{ id: false, name: true, email: false }
{ id: 1, name: 'Ada', email: 'ada@example.com' } { name: 'Grace' } { id: 1, name: 'Edited' }
Ada 36
{ name: 'Ada', email: 'ada@example.com' }
{ math: 90, art: 85 }
click at 5
key Enter
[ '1', 'true' ]
10 2
```

---

[← Previous: Infer](49-infer.md) · [Contents](../README.md) · [Next: Template Literal Types →](51-template-literal-types.md)
