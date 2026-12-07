# Running TypeScript

Browsers and Node.js run JavaScript, not TypeScript. The oldest answer is to compile first and run the output. A newer answer, used for every example in this book, is for the runtime to read `.ts` files directly. Node does that by *type stripping*: it replaces the type annotations with blank space and runs what is left. No type checking happens, no files are written, and error line numbers stay the same.

```ts
// Everything TypeScript-specific in this file is just removed.
interface Point {
  x: number;
  y: number;
}

function distance(a: Point, b: Point): number {
  return Math.hypot(b.x - a.x, b.y - a.y);
}

console.log(distance({ x: 0, y: 0 }, { x: 3, y: 4 }));

// This tells you which mode Node is using for TypeScript.
console.log(process.features.typescript);
```

```console
$ node running-typescript.ts
5
strip
```

Because Node does not check types, a file with a type error runs happily:

```ts
// file: wrong.ts
const count: number = "not a number";
console.log(count, typeof count);
```

```console
$ node wrong.ts
not a number string
```

Run `tsc` to catch what Node does not. This is why the workflow in this book is two steps: write code, run it with `node`, and run `npx tsc` (or let your editor do it) to check it.

## What can be stripped

Type stripping only works for syntax that disappears completely. That includes annotations, interfaces, type aliases, `import type`, `as` and `satisfies`, generics, `declare`, `abstract`, `readonly`, `public`/`private`/`protected`, and `override`. It does not include the few TypeScript features that produce JavaScript code:

| Syntax | Why it cannot be stripped | Alternative |
| --- | --- | --- |
| `enum` | Creates an object | A `const` object with `as const` |
| `namespace` containing code | Creates an object and a function | ES modules |
| Constructor parameter properties (`constructor(private x: number)`) | Generates assignments | Declare the field and assign it |
| `import x = require(...)`, `export = x` | CommonJS-only syntax | `import` and `export` |
| Legacy decorators | Generate code | Do the wrapping yourself, or compile first |

The compiler option `erasableSyntaxOnly` turns the first three of these into compile errors, so you learn about them in your editor before Node refuses to run the file. The [Enums](55-enums.md) example shows both the compiler error and Node's.

Node's rule for files is also strict:

- Use `.ts` (and `.mts`/`.cts`) extensions in your imports. Node resolves files exactly as named.
- Mark type-only imports with `import type` (see [Type-Only Imports](78-type-only-imports.md)).
- Node does not read `tsconfig.json`. Settings like `paths` or `target` have no effect on how Node runs your code.
- Files inside `node_modules` are not stripped, so published packages must ship JavaScript.

## Other ways to run TypeScript

- **Type stripping in Node** (this chapter) for scripts, servers, and tools, with no build step.
- **Compile with `tsc`, run the JavaScript.** Needed for libraries and for syntax that cannot be stripped. See [Compiling](82-compiling.md).
- **Other runtimes** such as Deno and Bun run TypeScript directly too, and also support the full language, enums included.
- **A bundler** (esbuild, Vite, and others) for front-end code. These strip or transform types as part of building.

In every case, `tsc --noEmit` is the type checker. The runtime and the checker are independent.

---

[← Previous: Compiling](82-compiling.md) · [Contents](../README.md) · [Next: TypeScript 7 →](84-typescript-7.md)
