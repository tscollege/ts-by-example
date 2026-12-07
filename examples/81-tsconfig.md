# tsconfig.json

A `tsconfig.json` file marks the root of a TypeScript project and holds the compiler options. When you run `tsc` with no arguments it finds this file, reads which files belong to the project, and checks them with those options. Editors read it too, so the same settings drive your red squiggles.

This is the configuration used for every example in this book:

```jsonc
// file: tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": ["esnext"],
    "module": "nodenext",
    "types": ["node"],
    "noEmit": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

```ts
// file: src/index.ts
console.log("project built from src/");
```

```console
$ node src/index.ts
project built from src/
```

```console
$ npx tsc
```

What the options do:

| Option | Meaning |
| --- | --- |
| `target`, `lib` | Which JavaScript version the code may use, and which built-in types exist. `esnext` means "the newest features". `"lib": ["esnext"]` leaves out the DOM types, which a Node program does not need. |
| `module` | `nodenext` follows Node's real module rules: ES modules, explicit file extensions, `package.json` `type` field. |
| `types` | Which `@types/*` packages are loaded globally. `["node"]` provides `process`, `Buffer`, and the `node:` modules. |
| `noEmit` | Only check. Do not write JavaScript. Node runs the `.ts` files directly. |
| `strict` | The family of strict checks: `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, and others. |
| `noUncheckedIndexedAccess` | `array[i]` and `record[key]` have type `T \| undefined`, since the element may be missing. |
| `exactOptionalPropertyTypes` | An optional property may be missing, but cannot be set to `undefined` unless the type says so. |
| `verbatimModuleSyntax` | Imports and exports are kept exactly as written. Type-only imports must say `type`. |
| `erasableSyntaxOnly` | Forbid syntax that needs code generation (`enum`, `namespace` with code, constructor parameter properties), so Node can strip the types. |
| `allowImportingTsExtensions` | Allow `import "./x.ts"`. Requires `noEmit` or a `rewriteRelativeImportExtensions` build. |
| `isolatedModules` | Every file must be understandable without looking at the others, which is what type stripping needs. |
| `noUncheckedSideEffectImports` | Error on `import "./missing"` when the file does not exist. |
| `moduleDetection: "force"` | Treat every file as a module, so top-level names in different files never clash. |
| `skipLibCheck` | Do not type-check `.d.ts` files from packages. Faster, and hides problems you cannot fix. |

The `include` list says which files belong to the project. To see the final result after defaults and `extends` are applied, ask `tsc`:

```console
$ npx tsc --showConfig
{
    "compilerOptions": {
        "allowImportingTsExtensions": true,
        "erasableSyntaxOnly": true,
        "exactOptionalPropertyTypes": true,
        "isolatedModules": true,
        "lib": [
            "esnext"
        ],
        "module": "nodenext",
        "moduleDetection": "force",
        "noEmit": true,
        "noUncheckedIndexedAccess": true,
        "noUncheckedSideEffectImports": true,
        "skipLibCheck": true,
        "strict": true,
        "target": "esnext",
        "types": [
            "node"
        ],
        "verbatimModuleSyntax": true,
        "moduleResolution": "nodenext",
        "preserveConstEnums": true
    },
    "files": [
        "./src/index.ts"
    ],
    "include": [
        "src"
    ]
}
```

The output lists the options alphabetically and includes `include`. Two options appear that we never wrote: `moduleResolution`, which is filled in from `module`, and `preserveConstEnums`, which `isolatedModules` turns on. Other useful features:

- **`extends`** shares settings: `{ "extends": "./tsconfig.base.json" }`. Your file's options override the base.
- **`tsc --init`** creates a starter file. In TypeScript 7 it writes a strict configuration similar to the one above.
- **Per-directory configs** are common in monorepos, each with its own `include`, tied together with project references (see [Compiling](82-compiling.md)).

If you used an older TypeScript you may have written `"strict": true` and `"esModuleInterop": true` by hand. Both are now the default behavior. See [TypeScript 7](84-typescript-7.md) for the full list of changed defaults.

---

[← Previous: Declaration Files](80-declaration-files.md) · [Contents](../README.md) · [Next: Compiling →](82-compiling.md)
