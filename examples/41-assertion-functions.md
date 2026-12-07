# Assertion Functions

An assertion function checks a condition and throws if it fails. Declaring it with an `asserts` return type tells the compiler that when the function returns normally, the condition holds, so the code after the call is narrowed. Think of it as a type guard that throws instead of returning a boolean.

```ts
import assert from "node:assert";

// `asserts condition` means: if this returns, `condition` is true.
// Assertion functions must be declared with `function` (or with an
// explicit type annotation) so that the compiler can find the signature.
function check(condition: unknown, message: string): asserts condition {
  if (!condition) {
    throw new Error(message);
  }
}

function firstLetter(name: string | undefined): string {
  check(name !== undefined, "name is required");
  // `name` is a `string` here. The compiler narrowed it.
  return name.charAt(0).toUpperCase();
}
console.log(firstLetter("ada"));

try {
  firstLetter(undefined);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// `asserts value is Type` narrows a value to a type.
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== "string") {
    throw new TypeError(`expected string, got ${typeof value}`);
  }
}

function shout(input: unknown): string {
  assertIsString(input);
  return input.toUpperCase() + "!"; // `input` is a string
}
console.log(shout("hey"));
try {
  shout(42);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// Assertion functions are good at validating data at the boundary of
// your program, once, so that the rest of the code can trust the types.
interface Config {
  port: number;
  host: string;
}

function assertIsConfig(value: unknown): asserts value is Config {
  if (typeof value !== "object" || value === null) {
    throw new TypeError("config must be an object");
  }
  const { port, host } = value as Record<string, unknown>;
  if (typeof port !== "number") throw new TypeError("port must be a number");
  if (typeof host !== "string") throw new TypeError("host must be a string");
}

const loaded: unknown = JSON.parse('{"port": 8080, "host": "localhost"}');
assertIsConfig(loaded);
console.log(`${loaded.host}:${loaded.port}`);

// Node's `assert` module is already typed this way: `assert(x)`
// asserts that `x` is truthy, and `assert.ok` and `assert.strictEqual`
// narrow similarly.
function lengthOf(value: string | null): number {
  assert(value !== null, "value must not be null");
  return value.length;
}
console.log(lengthOf("four"));

// Calling an assertion through a variable without an explicit type
// annotation does not narrow, and the compiler tells you so.
const arrowCheck = (condition: unknown): asserts condition => {
  if (!condition) throw new Error("failed");
};
function useArrow(value: string | undefined) {
  // @ts-expect-error Assertions require every name in the call target to be declared with an explicit type annotation.
  arrowCheck(value);
}
void useArrow;
```

```console
$ node assertion-functions.ts
A
name is required
HEY!
expected string, got number
localhost:8080
4
```

---

[← Previous: Type Predicates](40-type-predicates.md) · [Contents](../README.md) · [Next: Unknown and Any →](42-unknown-and-any.md)
