# Utility Types

TypeScript ships generic types that transform other types. They are built from mapped and conditional types, and they cover the most common transformations: making properties optional, picking some, omitting others, and extracting parts of function types.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  admin: boolean;
}

const ada: User = { id: 1, name: "Ada", email: "ada@example.com", admin: true };

// Partial<T>: every property becomes optional. Handy for updates.
function update(user: User, changes: Partial<User>): User {
  return { ...user, ...changes };
}
console.log(update(ada, { name: "Ada Lovelace" }).name);

// Required<T>: the opposite. Every property is mandatory.
type Draft = { title?: string; body?: string };
const complete: Required<Draft> = { title: "Hello", body: "World" };
console.log(complete);

// Readonly<T>: every property becomes readonly.
const frozen: Readonly<User> = ada;
console.log(frozen.name);

// Pick<T, K>: keep only some properties.
type Summary = Pick<User, "id" | "name">;
const summary: Summary = { id: 1, name: "Ada" };
console.log(summary);

// Omit<T, K>: keep everything except some properties.
type PublicUser = Omit<User, "email" | "admin">;
const pub: PublicUser = { id: 1, name: "Ada" };
console.log(pub);

// Record<K, V>: an object type with keys K and values V.
type Role = "viewer" | "editor";
const permissions: Record<Role, string[]> = {
  viewer: ["read"],
  editor: ["read", "write"],
};
console.log(permissions);

// Exclude<U, X> and Extract<U, X> filter union members.
type Primitive = string | number | boolean;
type NonString = Exclude<Primitive, string>; // number | boolean
type JustString = Extract<Primitive, string>; // string
const ns: NonString = 5;
const js: JustString = "s";
console.log(ns, js);

// NonNullable<T> removes `null` and `undefined`.
function compact<T>(items: (T | null | undefined)[]): NonNullable<T>[] {
  return items.filter((item): item is NonNullable<T> => item != null);
}
console.log(compact([1, null, 2, undefined, 3]));

// ReturnType<F> and Parameters<F> describe function types.
function createPoint(x: number, y: number) {
  return { x, y, label: `(${x}, ${y})` };
}
type Point = ReturnType<typeof createPoint>;
type PointArgs = Parameters<typeof createPoint>;
const args: PointArgs = [1, 2];
const point: Point = createPoint(...args);
console.log(point);

// Awaited<T> unwraps a promise type, and `ConstructorParameters` and
// `InstanceType` do the same for classes.
async function load(): Promise<string[]> {
  return ["a", "b"];
}
type Loaded = Awaited<ReturnType<typeof load>>; // string[]
const loaded: Loaded = await load();
console.log(loaded);

class Temperature {
  celsius: number;
  constructor(celsius: number) {
    this.celsius = celsius;
  }
}
type TempArgs = ConstructorParameters<typeof Temperature>; // [celsius: number]
type TempInstance = InstanceType<typeof Temperature>; // Temperature
const targs: TempArgs = [21];
const temp: TempInstance = new Temperature(...targs);
console.log(temp.celsius);

// String helpers: Uppercase, Lowercase, Capitalize, Uncapitalize.
type Loud = Uppercase<"hey">;
const loud: Loud = "HEY";
console.log(loud);

// They compose. A patch that must name at least the id:
type Patch = Pick<User, "id"> & Partial<Omit<User, "id">>;
const patch: Patch = { id: 1, admin: false };
console.log(patch);

// NoInfer<T> blocks inference from a position, `ThisType` and
// `Uppercase` families exist too. See the Generic Constraints example.
```

```console
$ node utility-types.ts
Ada Lovelace
{ title: 'Hello', body: 'World' }
Ada
{ id: 1, name: 'Ada' }
{ id: 1, name: 'Ada' }
{ viewer: [ 'read' ], editor: [ 'read', 'write' ] }
5 s
[ 1, 2, 3 ]
{ x: 1, y: 2, label: '(1, 2)' }
[ 'a', 'b' ]
21
HEY
{ id: 1, admin: false }
```

---

[← Previous: Template Literal Types](51-template-literal-types.md) · [Contents](../README.md) · [Next: Satisfies →](53-satisfies.md)
