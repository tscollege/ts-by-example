# Dynamic Imports

A static `import` at the top of a file always loads its module before the file runs. `import()` is an expression that loads a module on demand and returns a promise for its namespace object. Use it to load code lazily, to choose a module at runtime, or to load a module that might not exist. TypeScript types the result from the module's exports.

Two small modules to load, plus a JSON file:

```ts
// file: plugins/english.ts
export const name = "english";
export function greet(who: string): string {
  return `Hello, ${who}!`;
}
console.log("english plugin loaded");
```

```ts
// file: plugins/spanish.ts
export const name = "spanish";
export function greet(who: string): string {
  return `¡Hola, ${who}!`;
}
console.log("spanish plugin loaded");
```

```jsonc
// file: data.json
{ "version": "1.2.0", "features": ["a", "b"] }
```

The entry point:

```ts
// Import JSON with an import attribute. The `with { type: "json" }`
// part is required by Node, and TypeScript 7 only accepts `with`:
// the older `assert` keyword is gone. Static imports are hoisted.
import data from "./data.json" with { type: "json" };

// Nothing from the plugins has loaded yet.
console.log("start");

// `import()` returns a promise for the module namespace. The type
// of `english` is `typeof import("./plugins/english.ts")`, so
// `greet` is fully typed.
const english = await import("./plugins/english.ts");
console.log(english.greet("Ada"));

// Choose a module at runtime. A string that is not a literal gives
// the type `any`, so describe what a plugin must provide and check it.
interface Plugin {
  name: string;
  greet(who: string): string;
}

async function loadPlugin(language: string): Promise<Plugin> {
  const module: unknown = await import(`./plugins/${language}.ts`);
  const candidate = module as Partial<Plugin>;
  if (typeof candidate.name !== "string" || typeof candidate.greet !== "function") {
    throw new Error(`${language} is not a valid plugin`);
  }
  return candidate as Plugin;
}

const spanish = await loadPlugin("spanish");
console.log(spanish.name, spanish.greet("Grace"));

// A module that cannot be found rejects the promise, so you can
// handle it.
try {
  await loadPlugin("klingon");
} catch (error) {
  console.log(error instanceof Error ? (error as NodeJS.ErrnoException).code : error);
}

// Modules are cached. Importing again does not run the file again,
// so "english plugin loaded" is printed only once.
const again = await import("./plugins/english.ts");
console.log(again === english);

// Lazy loading in a function: only pay for the module when needed.
async function maybeGreet(enabled: boolean): Promise<string> {
  if (!enabled) return "skipped";
  const { greet } = await import("./plugins/english.ts");
  return greet("lazy");
}
console.log(await maybeGreet(false), await maybeGreet(true));

console.log(data.version, data.features.length);

// The same works dynamically.
const { default: dynamicData } = await import("./data.json", { with: { type: "json" } });
console.log(dynamicData.features);

// `import.meta` helps locate files next to the current module.
console.log(import.meta.dirname === import.meta.filename.replace(/\/[^/]+$/, ""));
```

```console
$ node dynamic-imports.ts
start
english plugin loaded
Hello, Ada!
spanish plugin loaded
spanish ¡Hola, Grace!
ERR_MODULE_NOT_FOUND
true
skipped Hello, lazy!
1.2.0 2
[ 'a', 'b' ]
true
```

---

[← Previous: Type-Only Imports](78-type-only-imports.md) · [Contents](../README.md) · [Next: Declaration Files →](80-declaration-files.md)
