# Enums

TypeScript has an `enum` keyword, but this book does not use it, and many teams avoid it today. An enum is not just a type. It generates a real JavaScript object, and the code to build it, which means it cannot be run by tools that only erase types, including Node's built-in TypeScript support. A plain object marked `as const`, plus a union type derived from it, does the same job with nothing extra.

```ts
// A const object holds the runtime values.
const Status = {
  Active: "active",
  Inactive: "inactive",
  Banned: "banned",
} as const;

// A type with the same name gives the union of the values. Types and
// values live in separate namespaces, so sharing a name is fine and
// mimics how an enum feels: `Status` is both a value and a type.
type Status = (typeof Status)[keyof typeof Status]; // "active" | "inactive" | "banned"

function describe(status: Status): string {
  switch (status) {
    case Status.Active:
      return "can sign in";
    case Status.Inactive:
      return "needs to verify";
    case Status.Banned:
      return "blocked";
  }
}

console.log(describe(Status.Active), "|", describe("banned"));

// Iterate the members like any object.
console.log(Object.keys(Status));
console.log(Object.values(Status));

// Numeric members work too. Unlike a real numeric enum, the object has
// no automatic reverse mapping from value to name, but you can build one.
const Level = { Debug: 0, Info: 1, Warn: 2, Error: 3 } as const;
type Level = (typeof Level)[keyof typeof Level]; // 0 | 1 | 2 | 3

function levelName(level: Level): string {
  const names = Object.keys(Level) as (keyof typeof Level)[];
  return names.find((name) => Level[name] === level) ?? "?";
}
console.log(levelName(Level.Warn), levelName(3));

// Values from outside need checking. A type guard built from the
// object keeps it in sync automatically.
function isStatus(value: unknown): value is Status {
  return Object.values(Status).includes(value as Status);
}
const incoming: unknown[] = ["active", "deleted", 42];
console.log(incoming.map(isStatus));

// When you do not need an object at runtime, a plain union of literals
// is the lightest option.
type Theme = "light" | "dark";
const theme: Theme = "dark";
console.log(theme);

// @ts-expect-error Type '"blue"' is not assignable to type 'Status'.
const wrong: Status = "blue";
console.log(wrong);
```

```console
$ node enums.ts
can sign in | blocked
[ 'Active', 'Inactive', 'Banned' ]
[ 'active', 'inactive', 'banned' ]
Warn Error
[ true, false, false ]
dark
blue
```

For comparison, here is what the real thing looks like:

```ts
// file: color-enum.ts
enum Color {
  Red,
  Green,
  Blue,
}

console.log(Color.Green, Color[1]);
```

Node cannot run it. Type stripping only deletes syntax, and an enum needs code to be generated:

```console
$ node color-enum.ts 2>&1 | grep SyntaxError
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

The compiler warns you earlier. The `erasableSyntaxOnly` option, which this book's `tsconfig.json` turns on, rejects enums, namespaces with code, and constructor parameter properties at compile time:

```console
$ npx tsc --ignoreConfig --noEmit --erasableSyntaxOnly --module nodenext color-enum.ts
color-enum.ts(2,6): error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
```

If you do use enums, compile with `tsc` to get JavaScript and run that, instead of running the `.ts` file directly.

---

[← Previous: Branded Types](54-branded-types.md) · [Contents](../README.md) · [Next: Classes →](56-classes.md)
