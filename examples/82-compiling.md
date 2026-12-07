# Compiling

`tsc` does two separate jobs: it **checks** types, and it can **emit** JavaScript. Most of this book only checks, because Node runs the `.ts` files directly. You still need to emit when you publish a library, target a runtime that cannot read TypeScript, or want plain `.js` and `.d.ts` files as build output. In TypeScript 7 `tsc` is a native, multi-threaded program, so both jobs are much faster than before.

Here is a small program made of two files:

```ts
// file: helper.ts
export function helper(word: string): string {
  return `hello, ${word}`;
}
```

```ts
import { helper } from "./helper.ts";

interface Greeting {
  text: string;
}

const greeting: Greeting = { text: helper("compiled") };
console.log(greeting.text);
```

Check the types without producing any files. The project's `tsconfig.json` already says `"noEmit": true`, and silence means success:

```console
$ npx tsc
```

To emit JavaScript, make a second config that extends the first and turns emit on. Because we import with `.ts` extensions, `rewriteRelativeImportExtensions` changes them to `.js` in the output so that the result runs everywhere:

```jsonc
// file: tsconfig.build.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": ".",
    "allowImportingTsExtensions": false,
    "rewriteRelativeImportExtensions": true,
    "declaration": true,
    "sourceMap": true
  },
  "include": ["*.ts"]
}
```

```console
$ npx tsc -p tsconfig.build.json
```

```console
$ ls dist
compiling.d.ts
compiling.js
compiling.js.map
helper.d.ts
helper.js
helper.js.map
```

The compiler wrote the JavaScript, a declaration file for each module, and source maps for debuggers. Open the JavaScript and you can see exactly what was erased: the interface and every annotation are gone, and the import now points at `.js`.

```console
$ cat dist/compiling.js
import { helper } from "./helper.js";
const greeting = { text: helper("compiled") };
console.log(greeting.text);
//# sourceMappingURL=compiling.js.map
```

```console
$ node dist/compiling.js
hello, compiled
```

```console
$ cat dist/helper.d.ts
export declare function helper(word: string): string;
```

## Commonly used commands and flags

| Command | What it does |
| --- | --- |
| `tsc` | Check (and emit, if the config says so) the project in the current directory. |
| `tsc -p path/to/tsconfig.json` | Use a specific config file. |
| `tsc --noEmit` | Only type-check. |
| `tsc --watch` | Re-check whenever a file changes. TypeScript 7 has a rebuilt watch mode with an efficient native file watcher. |
| `tsc --showConfig` | Print the final configuration. |
| `tsc --listFilesOnly` | List the files that are part of the program. |
| `tsc --extendedDiagnostics` | Print timings and memory use. |
| `tsc --build` (`-b`) | Build a graph of projects that depend on each other (project references), skipping the ones that are up to date. |
| `tsc --init` | Write a starter `tsconfig.json`. |
| `tsc --ignoreConfig file.ts` | Compile named files with default options, ignoring any `tsconfig.json`. |

TypeScript 7 refuses to take file names on the command line when a `tsconfig.json` is present, because the file names would silently bypass your settings. Pass `--ignoreConfig` to say that is what you want:

```console
$ npx tsc helper.ts
error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline. Use '--ignoreConfig' to skip this error.
```

## Parallelism

The native compiler uses several threads for parsing, type checking, and emit. Three new flags control it:

- `--checkers <n>` sets how many type-checking workers each project gets. The default is 4. More workers can make a big project faster at the cost of memory, and fewer is kinder to a small CI machine. Use `--checkers 1` for the most predictable result.
- `--builders <n>` sets how many projects `--build` builds at the same time. The total number of checkers is the product of the two numbers.
- `--singleThreaded` turns all of it off, which helps when debugging or comparing timings.

```console
$ npx tsc --singleThreaded
```

These flags only change how fast you get the answer. In rare cases the number of checkers can change the order in which type errors are discovered, so it is best to use the same value everywhere you build.

---

[← Previous: tsconfig.json](81-tsconfig.md) · [Contents](../README.md) · [Next: Running TypeScript →](83-running-typescript.md)
