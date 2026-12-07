# Interfaces

An interface describes the shape of an object: its properties and methods. Interfaces are open (they can be extended and merged), they compose with `extends`, and they give good error messages. They exist only at compile time and leave no trace in the generated JavaScript.

```ts
// Properties, optional properties, readonly properties and methods.
interface Person {
  readonly id: number;
  name: string;
  email?: string;
  greet(other: string): string;
}

const ada: Person = {
  id: 1,
  name: "Ada",
  greet(other) {
    return `Hello ${other}, I'm ${this.name}`;
  },
};
console.log(ada.greet("Grace"));

// Any object with the right shape fits the interface. There is no
// `implements` required for plain objects.
function describe(p: Pick<Person, "id" | "name">): string {
  return `#${p.id} ${p.name}`;
}
console.log(describe(ada));

// An interface can extend others, adding to them.
interface Employee extends Person {
  company: string;
}
interface Manager extends Employee {
  reports: Employee[];
}

const grace: Manager = {
  id: 2,
  name: "Grace",
  company: "Navy",
  reports: [],
  greet: (other) => `Welcome, ${other}`,
};
console.log(grace.company, grace.reports.length);

// Extending several interfaces at once combines them.
interface Timestamped {
  createdAt: Date;
}
interface Named {
  name: string;
}
interface Document extends Timestamped, Named {
  body: string;
}
const doc: Document = { createdAt: new Date(0), name: "readme", body: "hi" };
console.log(doc.name, doc.createdAt.getTime());

// Interfaces are generic, too.
interface Box<T> {
  value: T;
  map<U>(fn: (value: T) => U): Box<U>;
}
function box<T>(value: T): Box<T> {
  return { value, map: (fn) => box(fn(value)) };
}
console.log(box(21).map((n) => n * 2).value);

// An interface can describe functions and indexable things.
interface Comparator<T> {
  (a: T, b: T): number;
}
const byLength: Comparator<string> = (a, b) => a.length - b.length;
console.log(["ccc", "a", "bb"].sort(byLength));

interface StringMap {
  [key: string]: string;
}
const labels: StringMap = { ok: "Fine", err: "Broken" };
console.log(labels.ok);

// Declaration merging: two interfaces with the same name combine.
// This is how libraries let you add to their types.
interface Settings {
  theme: string;
}
interface Settings {
  fontSize: number;
}
const settings: Settings = { theme: "dark", fontSize: 14 };
console.log(settings);

// Excess property checking and missing properties are enforced.
// @ts-expect-error Property 'fontSize' is missing in type '{ theme: string; }' but required in type 'Settings'.
const incomplete: Settings = { theme: "light" };
```

```console
$ node interfaces.ts
Hello Grace, I'm Ada
#1 Ada
Navy 0
readme 0
42
[ 'a', 'bb', 'ccc' ]
Fine
{ theme: 'dark', fontSize: 14 }
```

**Interface or type alias?** For object shapes they are interchangeable in most code. Interfaces can be merged and extended with `extends`. Type aliases can name unions, tuples, and mapped types, and cannot be merged. Pick one convention and keep to it.

---

[← Previous: Type Aliases](34-type-aliases.md) · [Contents](../README.md) · [Next: Union Types →](36-union-types.md)
