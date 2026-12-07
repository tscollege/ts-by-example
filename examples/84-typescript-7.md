# TypeScript 7

TypeScript 7.0 is a native port of the compiler and language service, written in Go. The language is the same, and the type checker was ported as faithfully as possible so that results stay consistent with TypeScript 6. What changed is the speed, the tooling around it, and a cleanup: 7.0 adopts the new defaults introduced in 6.0 and turns everything 6.0 deprecated into an error. This page is a map of what that means for your code. The details come from the [TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/).

```console
$ npx tsc --version
Version 7.0.2
```

## Install

```sh
npm install -D typescript
```

That gives you the native `tsc` executable. The team reports full builds that are typically 8 to 12 times faster than TypeScript 6, with lower memory use, plus a language server with a better editor experience. Parsing, type checking, and emitting run in parallel (see [Compiling](82-compiling.md) for `--checkers`, `--builders`, and `--singleThreaded`).

Nightly builds are published under the `next` tag of the same package: `npm install -D typescript@next`. The `@typescript/native-preview` package that carried earlier previews is no longer the way to get them.

## Changed defaults

If your `tsconfig.json` does not say otherwise:

| Option | New default |
| --- | --- |
| `strict` | `true` |
| `module` | `esnext` |
| `target` | The newest stable ECMAScript version before `esnext` |
| `noUncheckedSideEffectImports` | `true` |
| `libReplacement` | `false` |
| `stableTypeOrdering` | `true`, and it cannot be turned off |
| `rootDir` | The directory containing `tsconfig.json`, not inferred from your files |
| `types` | `[]`, not "every `@types` package found" |

The last two are the ones that surprise people. A project whose sources live in `src/` should now say so:

```jsonc
{
  "compilerOptions": {
    "rootDir": "./src",
    "types": ["node"]
  },
  "include": ["./src"]
}
```

With `types` empty by default, globals such as `process` are not available until you list the package that declares them. Strict mode is also on by default. Both show up when you compile a file with no configuration at all:

```ts
// file: defaults.ts
export function identity(x) {
  return x;
}
console.log(process.argv.length);
```

```console
$ npx tsc --ignoreConfig --noEmit defaults.ts
defaults.ts(2,26): error TS7006: Parameter 'x' implicitly has an 'any' type.
defaults.ts(5,13): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
```

## Removed options

Everything that 6.0 deprecated is now an error and has no effect:

| Removed | Use instead |
| --- | --- |
| `target: es5` | A newer target. Downlevel with a bundler if you must. |
| `downlevelIteration` | Not needed |
| `moduleResolution: node` / `node10`, `classic` | `nodenext` or `bundler` |
| `module: amd`, `umd`, `systemjs`, `none` | `esnext`, `preserve`, or `nodenext` |
| `baseUrl` | Make `paths` entries relative to the project root |
| `esModuleInterop: false`, `allowSyntheticDefaultImports: false` | Always on |
| `alwaysStrict: false` | Always on |
| `module` keyword in `namespace` declarations | `namespace` |
| `asserts` in import statements | `with` (import attributes) |

The compiler says so directly:

```console
$ npx tsc --ignoreConfig --noEmit --target es5 defaults.ts
error TS5108: Option 'target=ES5' has been removed. Please remove it from your configuration.
```

```console
$ npx tsc --ignoreConfig --noEmit --baseUrl . defaults.ts
error TS5102: Option 'baseUrl' has been removed. Please remove it from your configuration.
```

```console
$ npx tsc --ignoreConfig --noEmit --module commonjs --moduleResolution node10 defaults.ts
error TS5108: Option 'moduleResolution=node10' has been removed. Please remove it from your configuration.
```

## Behavior changes

- **Files on the command line.** `tsc file.ts` with a `tsconfig.json` in the folder is an error unless you add `--ignoreConfig`.
- **Unicode in template literal types.** Inference now splits strings by code point, so `` `${infer Head}${infer Tail}` `` matches `"😀abc"` as `"😀"` and `"abc"`, instead of cutting the emoji in half. See [Template Literal Types](51-template-literal-types.md). Type-level code that deliberately counted UTF-16 units must change.
- **JavaScript files.** JSDoc handling now follows the rules for `.ts` files. Values are not accepted where types are expected (write `typeof value`), `@enum` is not special, Closure-style function types like `function(string): void` are not recognized, and a few legacy patterns are no longer given special treatment.

## No compiler API yet

7.0 does not ship a programmatic API. A new, different API is expected in 7.1. Tools that import `typescript` as a library need the 6.0 API in the meantime. That includes typescript-eslint, and editor tooling for Vue, Svelte, Astro, MDX, and Angular templates. The team publishes a compatibility package, `@typescript/typescript6`, which provides a `tsc6` executable and re-exports the 6.0 API. Alias it so that library consumers keep working, and add TypeScript 7 under another name so that `npx tsc` is the native one:

```jsonc
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

In editors, the new language server speaks the Language Server Protocol and has its own VS Code extension. If a project depends on language-server plugins, the editor can be switched back to 6.0 with the "Disable TypeScript 7 Language Server" command, while `tsc` in CI still uses 7.

## Migrating

1. Upgrade to TypeScript 6.0 first and fix every deprecation warning. Code that compiles cleanly there, with no `ignoreDeprecations`, compiles the same under 7.0.
2. Install TypeScript 7.0, run `npx tsc`, and fix what is left: usually `rootDir` and `types`.
3. Keep `@typescript/typescript6` alongside it for tools that still need the old API.
4. Run `tsc` with the same `--checkers` value on every machine so type-error order is the same locally and in CI.

---

[← Previous: Running TypeScript](83-running-typescript.md) · [Contents](../README.md) · [Next: Files →](85-files.md)
