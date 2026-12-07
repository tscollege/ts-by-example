# Type-Only Imports

Types do not exist at runtime, so an import that brings in only a type must disappear from the output. Tools that erase types one file at a time, including Node itself, cannot tell whether a name is a type or a value, because they never look in the other file. The `import type` syntax removes the guesswork, and the `verbatimModuleSyntax` option makes the compiler insist on it.

A module with one type and one value:

```ts
// file: user.ts
export interface User {
  id: number;
  name: string;
}

export function createUser(name: string): User {
  return { id: 1, name };
}
```

The entry point imports both, marking the type:

```ts
import { createUser, type User } from "./user.ts";
import type { User as UserAlias } from "./user.ts";

// `type User` here is erased entirely. `createUser` stays.
function greet(user: User): string {
  return `Hello, ${user.name}`;
}
console.log(greet(createUser("Ada")));

// A type-only import can be used in type positions only.
const alias: UserAlias = { id: 2, name: "Grace" };
console.log(alias.name);

// Using it as a value is an error. (Wrapped in a function that never runs,
// because the name does not exist at runtime.)
function misuse() {
  // @ts-expect-error 'UserAlias' only refers to a type, but is being used as a value here.
  return new UserAlias();
}
void misuse;

// `export type` does the same for re-exports.
export type { User };
```

```console
$ node type-only-imports.ts
Hello, Ada
Grace
```

Now leave out the `type` keyword and see what goes wrong. This file imports the interface as if it were a value:

```ts
// file: bad.ts
import { User, createUser } from "./user.ts";

const user: User = createUser("Ada");
console.log(user);
```

The compiler reports it when `verbatimModuleSyntax` is on:

```console
$ npx tsc --noEmit --ignoreConfig --module nodenext --verbatimModuleSyntax --allowImportingTsExtensions --types node bad.ts
bad.ts(2,10): error TS1484: 'User' is a type and must be imported using a type-only import when 'verbatimModuleSyntax' is enabled.
```

Node would not catch the mistake in the editor, but it fails at runtime. When it erases the types it keeps the import of `User`, and `user.ts` has no value with that name:

```console
$ node bad.ts 2>&1 | grep SyntaxError
SyntaxError: The requested module './user.ts' does not provide an export named 'User'
```

The rule is simple: if a name is only ever used as a type, import it with `type`, either on the whole statement (`import type { A } from ...`) or per name (`import { type A, b } from ...`). With `verbatimModuleSyntax` the compiler enforces it, and what you write is exactly what is emitted.

---

[← Previous: Modules](77-modules.md) · [Contents](../README.md) · [Next: Dynamic Imports →](79-dynamic-imports.md)
