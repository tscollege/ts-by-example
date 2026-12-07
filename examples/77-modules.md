# Modules

Any file with a top-level `import` or `export` is a module, with its own scope. Modules share code through explicit exports, and TypeScript follows the standard ECMAScript module syntax. This example uses three files, so the code blocks are labelled with their file names.

First, a module with several kinds of exports:

```ts
// file: math.ts

// A named export. Importers use the exact name.
export const PI = 3.14159;

// Declare first, export later is the same thing.
function add(a: number, b: number): number {
  return a + b;
}
export { add };

// Rename on the way out.
function sub(a: number, b: number): number {
  return a - b;
}
export { sub as subtract };

// Types are exported the same way, and erased at runtime.
export type Point = { x: number; y: number };

// A module may have one default export.
export default function multiply(a: number, b: number): number {
  return a * b;
}

// Code at the top level of a module runs once, the first time it is
// imported, no matter how many files import it.
console.log("math.ts loaded");
```

A folder can hide its structure behind an `index.ts` that re-exports:

```ts
// file: geometry/shapes.ts
export class Circle {
  radius: number;
  constructor(radius: number) {
    this.radius = radius;
  }
}

export function area(circle: Circle): number {
  return Math.PI * circle.radius ** 2;
}

// Not exported, so it stays private to this file.
export const secretCount = 0;
```

```ts
// file: geometry/index.ts

// Re-export everything, or pick names.
export * from "./shapes.ts";
export { default as multiply } from "../math.ts";
```

Now the entry point that imports them all:

```ts
import multiply, { add, PI, subtract, type Point } from "./math.ts";
import * as math from "./math.ts";
import { Circle, area, multiply as alsoMultiply } from "./geometry/index.ts";

// Named imports use the exported names, the default import is
// named by the importer, and `as` renames.
console.log(add(1, 2), subtract(5, 3), multiply(3, 4), PI);

// A namespace import collects every export into one object.
console.log(Object.keys(math), math.default === multiply);

// Imports through the folder's `index.ts`.
const circle = new Circle(2);
console.log(area(circle).toFixed(2), alsoMultiply === multiply);

// Types imported with `type` are checked but erased.
const origin: Point = { x: 0, y: 0 };
console.log(origin);

// Imports are live, read-only views of the export. You cannot assign
// to them from the importing module.
function reassign() {
  // @ts-expect-error Cannot assign to 'PI' because it is an import.
  PI = 3;
}
void reassign;

// `import.meta` describes the current module.
console.log(import.meta.url.startsWith("file://"), import.meta.filename.endsWith("modules.ts"));
```

```console
$ node modules.ts
math.ts loaded
3 2 12 3.14159
[ 'PI', 'add', 'default', 'subtract' ] true
12.57 true
{ x: 0, y: 0 }
true true
```

Things to know:

- **Extensions are required.** With `"module": "nodenext"`, relative imports are written exactly as Node resolves them, including the `.ts` extension. The compiler option `allowImportingTsExtensions` permits that when you do not emit JavaScript. If you do emit, add `rewriteRelativeImportExtensions` and the compiler will change `.ts` to `.js` in the output.
- **ES modules only.** Add `"type": "module"` to `package.json` so `.ts` and `.js` files are treated as ES modules. TypeScript 7 no longer supports the old `amd`, `umd`, and `systemjs` module formats.
- **Third-party packages** are imported by name: `import { z } from "zod"`. Types come with the package or from `@types/...`.

---

[← Previous: HTTP Client](76-http-client.md) · [Contents](../README.md) · [Next: Type-Only Imports →](78-type-only-imports.md)
