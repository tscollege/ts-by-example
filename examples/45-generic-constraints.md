# Generic Constraints

An unconstrained type parameter can be anything, so inside the function you can do almost nothing with it. A constraint, written `T extends Something`, says what a type argument must at least look like. In return you may use whatever the constraint guarantees.

```ts
// Without a constraint, `T` could have no `length`.
function longestBad<T>(a: T, b: T): T {
  // @ts-expect-error Property 'length' does not exist on type 'T'.
  return a.length >= b.length ? a : b;
}
void longestBad;

// With the constraint, anything with a numeric `length` is allowed:
// strings, arrays, and your own types. The result keeps its type.
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}
console.log(longest("apple", "fig"));
console.log(longest([1, 2], [1, 2, 3]));
// @ts-expect-error Argument of type 'number' is not assignable to parameter of type '{ length: number; }'.
longest(10, 20);

// `keyof` plus a constraint links a key to the object it comes from.
// `K extends keyof T` means K is one of T's property names.
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { name: "Ada", age: 36 };
const name = getProperty(user, "name"); // string
const age = getProperty(user, "age"); // number
console.log(name, age);
// @ts-expect-error Argument of type '"email"' is not assignable to parameter of type '"age" | "name"'.
getProperty(user, "email");

// Constrain a type parameter by another one.
function assign<T extends object, U extends Partial<T>>(target: T, patch: U): T & U {
  return Object.assign(target, patch);
}
console.log(assign({ a: 1, b: 2 }, { b: 3 }));

// Constrain to a function type.
function callTwice<F extends (...args: never[]) => unknown>(fn: F, ...args: Parameters<F>) {
  fn(...args);
  return fn(...args) as ReturnType<F>;
}
let calls = 0;
console.log(callTwice((step: number) => (calls += step), 5), calls);

// Constrain to a constructor, to build things.
function createAll<T>(Class: new (id: number) => T, ids: number[]): T[] {
  return ids.map((id) => new Class(id));
}
class Item {
  id: number;
  constructor(id: number) {
    this.id = id;
  }
}
console.log(createAll(Item, [1, 2]));

// `const` type parameters ask the compiler to infer the most precise
// type, as if the argument ended with `as const`.
function tuple<const T extends readonly unknown[]>(...items: T): T {
  return items;
}
const t = tuple("a", 1, true); // readonly ["a", 1, true]
console.log(t);

// `NoInfer` stops a parameter from being used to infer `T`, so
// inference comes only from the places you choose.
function pick<T extends string>(options: T[], preferred: NoInfer<T>): T {
  return options.includes(preferred) ? preferred : (options[0] as T);
}
console.log(pick(["red", "green"], "green"));
// @ts-expect-error Argument of type '"blue"' is not assignable to parameter of type '"green" | "red"'.
pick(["red", "green"], "blue");
```

```console
$ node generic-constraints.ts
apple
[ 1, 2, 3 ]
Ada 36
{ a: 1, b: 3 }
10 10
[ Item { id: 1 }, Item { id: 2 } ]
[ 'a', 1, true ]
green
```

---

[← Previous: Generics](44-generics.md) · [Contents](../README.md) · [Next: Keyof and Typeof →](46-keyof-and-typeof.md)
