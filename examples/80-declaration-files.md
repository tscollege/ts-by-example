# Declaration Files

A declaration file, ending in `.d.ts`, describes the types of code that exists somewhere else: a plain JavaScript file, a package with no types, or a global provided by the runtime. It contains only declarations, so it produces no JavaScript. This is how the whole `@types/...` ecosystem works, and it is how you add types to JavaScript you cannot convert.

Suppose a legacy JavaScript module:

```js
// file: legacy.js
export function add(a, b) {
  return a + b;
}

export function greet(name, options) {
  const greeting = (options && options.greeting) || "Hello";
  return `${greeting}, ${name}!`;
}

export const VERSION = "1.0.0";

export class Counter {
  constructor(start) {
    this.count = start || 0;
  }
  increment() {
    return ++this.count;
  }
}
```

Next to it, a declaration file with the same name gives it types. TypeScript finds `legacy.d.ts` automatically when you import `./legacy.js`:

```ts
// file: legacy.d.ts
export function add(a: number, b: number): number;

export interface GreetOptions {
  greeting?: string;
}
export function greet(name: string, options?: GreetOptions): string;

export const VERSION: string;

export class Counter {
  count: number;
  constructor(start?: number);
  increment(): number;
}
```

A declaration describes a shape and never contains an implementation, so there are no function bodies and no initializers. The entry point uses the module as if it were written in TypeScript:

```ts
import { add, greet, Counter, VERSION } from "./legacy.js";

console.log(add(1, 2), greet("Ada"), greet("Grace", { greeting: "Hi" }));
console.log(VERSION, new Counter(5).increment());

// The types are checked against the declaration.
// @ts-expect-error Argument of type 'string' is not assignable to parameter of type 'number'.
add("1", 2);

// A declaration file can also describe globals the runtime provides.
// `declare` says "this exists, I am not creating it". Here we type a
// variable that we set up ourselves, to stand in for one injected by a host.
declare const __BUILD__: { version: string };
(globalThis as Record<string, unknown>).__BUILD__ = { version: "7.0" };
console.log(__BUILD__.version);

// Extend an existing global interface from inside a module with
// `declare global`. This adds a method to every array type.
declare global {
  interface Array<T> {
    last(): T | undefined;
  }
}
Array.prototype.last = function <T>(this: T[]): T | undefined {
  return this[this.length - 1];
};
console.log([1, 2, 3].last());
```

```console
$ node declaration-files.ts
3 Hello, Ada! Hi, Grace!
1.0.0 6
7.0
3
```

Where declaration files come from:

- **Shipped with a package.** A package's `package.json` points at them with the `types` field. Most modern packages do this.
- **DefinitelyTyped.** For packages without types, install them separately, for example `npm install -D @types/express`.
- **Generated.** Setting `"declaration": true` makes `tsc` write a `.d.ts` for every TypeScript file, which is what a library publishes alongside its JavaScript.
- **Handwritten**, as above, for untyped code of your own.

---

[← Previous: Dynamic Imports](79-dynamic-imports.md) · [Contents](../README.md) · [Next: tsconfig.json →](81-tsconfig.md)
