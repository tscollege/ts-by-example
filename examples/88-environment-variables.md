# Environment Variables

Environment variables configure a program from the outside: ports, API keys, feature switches. In Node they are on `process.env`, an object whose values are strings, and any missing variable is `undefined`. The type system helps by making you deal with both facts.

```ts
import { parseEnv } from "node:util";

// `process.env` is typed `{ [key: string]: string | undefined }`.
// Every variable is a string, or missing.
const custom: string | undefined = process.env["GREETING"];
console.log(custom);

// Provide defaults with `??`, which only replaces `undefined`.
const greeting = process.env["GREETING"] ?? "hello";
console.log(greeting);

// Numbers and booleans arrive as text, so convert them yourself.
const port = Number(process.env["PORT"] ?? "8080");
const debug = process.env["DEBUG"] === "true";
console.log(port + 1, debug);

// A required variable should fail early, with a clear message,
// instead of an `undefined` showing up much later.
function required(name: string): string {
  const value = process.env[name];
  if (value === undefined || value === "") {
    throw new Error(`missing required environment variable ${name}`);
  }
  return value;
}

try {
  required("DATABASE_URL");
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// Put all configuration in one typed object, validated once at
// startup. The rest of the program never touches `process.env`.
type Config = { port: number; debug: boolean; name: string };

function loadConfig(env: Record<string, string | undefined>): Config {
  const port = Number(env["PORT"] ?? "8080");
  if (!Number.isInteger(port) || port <= 0) {
    throw new Error(`PORT must be a positive integer, got "${env["PORT"]}"`);
  }
  return {
    port,
    debug: env["DEBUG"] === "true",
    name: env["APP_NAME"] ?? "app",
  };
}

console.log(loadConfig(process.env));
console.log(loadConfig({ PORT: "3000", APP_NAME: "demo" }));
try {
  loadConfig({ PORT: "abc" });
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// Assigning converts to string. Assigning `undefined` is not the
// same as deleting, so use `delete` to remove a variable.
process.env["TEMP_FLAG"] = "1";
console.log(process.env["TEMP_FLAG"]);
delete process.env["TEMP_FLAG"];
console.log("TEMP_FLAG" in process.env);

// `.env` files hold variables for development. Node can load one
// with the `--env-file` flag (see below), or you can parse text
// yourself with `util.parseEnv`.
const parsed = parseEnv("A=1\nB='two words'\n# comment\nC=3");
console.log({ ...parsed });
```

```console
$ node environment-variables.ts
undefined
hello
8081 false
missing required environment variable DATABASE_URL
{ port: 8080, debug: false, name: 'app' }
{ port: 3000, debug: false, name: 'demo' }
PORT must be a positive integer, got "abc"
1
false
{ A: '1', B: 'two words', C: '3' }
```

Set variables for one run by putting them before the command, and see how the program changes:

```console
$ GREETING=hi PORT=3000 DEBUG=true APP_NAME=demo node environment-variables.ts | head -n 5
hi
hi
3001 true
missing required environment variable DATABASE_URL
{ port: 3000, debug: true, name: 'demo' }
```

Or keep them in a `.env` file and load it with `--env-file`:

```console
$ printf 'GREETING=from file\nPORT=9000\n' > .env
```

```console
$ node --env-file=.env environment-variables.ts | head -n 3
from file
from file
9001 false
```

Do not commit a `.env` file that holds secrets, and remember that environment variables are visible to every child process you start.

---

[← Previous: Paths](87-paths.md) · [Contents](../README.md) · [Next: Command-Line Arguments →](89-command-line-arguments.md)
