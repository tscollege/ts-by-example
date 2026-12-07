# Hello World

Our first program prints the classic "Hello, World!" message. TypeScript is JavaScript with a static type system on top, so every JavaScript program is already a valid TypeScript program. The types are what you add.

```ts
// A `const` binding cannot be reassigned. The `: string` after the
// name is a type annotation: it tells the compiler what kind of
// value this variable holds.
const greeting: string = "Hello, World!";

// `console.log` writes a line to standard output.
console.log(greeting);
```

To run the program, pass the file straight to Node.js. Node 24 and newer can run `.ts` files directly by erasing the type annotations before executing the code. No separate build step is needed.

```console
$ node hello-world.ts
Hello, World!
```

Running a file with Node does not check your types. It only removes them. Type checking is the job of `tsc`, the TypeScript compiler. In TypeScript 7 `tsc` is a native binary written in Go, so it starts quickly and checks large projects in a fraction of the time the JavaScript version took.

```console
$ npx tsc
```

When the program has no type errors `tsc` prints nothing and exits with status 0. If you want to see what an error looks like, change the annotation to `number` and run it again:

```console
$ sed 's/: string/: number/' hello-world.ts > broken.ts
```

```console
$ npx tsc --ignoreConfig --noEmit broken.ts
broken.ts(4,7): error TS2322: Type 'string' is not assignable to type 'number'.
```

TypeScript 7 refuses to take file names on the command line when a `tsconfig.json` is present, because that silently ignores your project settings. `--ignoreConfig` says you really mean it.

Throughout this book each example is a complete program in a single file that you can run with `node <name>.ts` and check with `tsc`. See the [README](../README.md) for how to set up a project to follow along.

---

[Contents](../README.md) · [Next: Values →](02-values.md)
