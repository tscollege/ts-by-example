# Errors

JavaScript reports problems by throwing. A thrown value unwinds the call stack until some `try/catch` handles it. You can throw anything, but you should throw `Error` objects, since they carry a message and a stack trace. TypeScript types the caught value as `unknown`, because it cannot know what was thrown.

```ts
// Throw an `Error` with a message.
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("division by zero");
  }
  return a / b;
}

// `try` runs the code, `catch` handles a throw, `finally` always runs.
try {
  console.log(divide(10, 2));
  console.log(divide(1, 0));
  console.log("never printed");
} catch (error) {
  // `error` is `unknown`, so narrow it before use.
  if (error instanceof Error) {
    console.log("caught:", error.message, "|", error.name);
  }
} finally {
  console.log("cleanup runs either way");
}

// Anything can be thrown, so `catch` cannot assume an `Error`.
try {
  throw "a plain string";
} catch (error) {
  console.log(typeof error, error);
}

// A helper to get a message from any caught value.
function messageOf(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}
console.log(messageOf(new Error("real")), messageOf(404), messageOf(null));

// The built-in error classes tell you what went wrong.
const nothing = null as unknown as { property: string };
const attempts: (() => unknown)[] = [
  () => nothing.property,
  () => JSON.parse("{"),
  () => new Array(-1),
  () => decodeURIComponent("%"),
  () => (1).toFixed(101),
];
for (const attempt of attempts) {
  try {
    attempt();
  } catch (error) {
    console.log(error instanceof Error ? error.name : "unknown");
  }
}

// Rethrow what you cannot handle, and let the rest through.
function parsePort(text: string): number {
  try {
    const port = Number(text);
    if (!Number.isInteger(port)) throw new TypeError(`not an integer: ${text}`);
    return port;
  } catch (error) {
    if (error instanceof TypeError) return 8080; // handled with a default
    throw error; // anything else is unexpected
  }
}
console.log(parsePort("3000"), parsePort("abc"));

// Add context while keeping the original error as the `cause`.
function loadConfig(text: string) {
  try {
    return JSON.parse(text);
  } catch (error) {
    throw new Error("could not load config", { cause: error });
  }
}
try {
  loadConfig("{ broken");
} catch (error) {
  if (error instanceof Error) {
    console.log(error.message, "<-", error.cause instanceof SyntaxError ? "SyntaxError" : error.cause);
  }
}

// `finally` runs even when `try` returns, which makes it the place
// for cleanup. A `return` in `finally` would override, so avoid it.
function withCleanup(): string {
  try {
    return "from try";
  } finally {
    console.log("finally ran first");
  }
}
console.log(withCleanup());

// You can leave out the catch binding when you do not need the error.
try {
  JSON.parse("nope");
} catch {
  console.log("invalid JSON");
}

// `AggregateError` holds several errors at once, for example when
// every promise in `Promise.any` fails.
const combined = new AggregateError([new Error("one"), new Error("two")], "several failed");
console.log(combined.message, combined.errors.length);
```

```console
$ node errors.ts
5
caught: division by zero | Error
cleanup runs either way
string a plain string
real 404 null
TypeError
SyntaxError
RangeError
URIError
RangeError
3000 8080
could not load config <- SyntaxError
finally ran first
from try
invalid JSON
several failed 2
```

---

[← Previous: Generators](64-generators.md) · [Contents](../README.md) · [Next: Custom Errors →](66-custom-errors.md)
