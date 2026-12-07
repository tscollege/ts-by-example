# Result Types

Exceptions do not appear in a function's type. Nothing in `parse(text: string): number` tells the caller that it can fail. A `Result` type fixes that: the function returns either a success or a failure as an ordinary value, and the compiler forces the caller to look at which one it got. It is built from a discriminated union.

```ts
// A result is one of two shapes, told apart by `ok`.
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

// Small constructors keep the code readable.
const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
const err = <E>(error: E): Result<never, E> => ({ ok: false, error });

// The signature now says this can fail, and how.
type ParseError = { kind: "empty" } | { kind: "not-a-number"; input: string };

function parseNumber(input: string): Result<number, ParseError> {
  if (input.trim() === "") return err({ kind: "empty" });
  const n = Number(input);
  return Number.isNaN(n) ? err({ kind: "not-a-number", input }) : ok(n);
}

// The caller must check `ok` before touching `value`.
for (const input of ["42", "", "abc"]) {
  const result = parseNumber(input);
  if (result.ok) {
    console.log("parsed", result.value + 1);
  } else {
    // `error` is available only here, and is a `ParseError`.
    console.log("failed", result.error.kind);
  }
}

// Using the value without checking is a compile error.
const unchecked = parseNumber("1");
// @ts-expect-error Property 'value' does not exist on type 'Result<number, ParseError>'.
unchecked.value;

// Helpers to transform results without checking them each time.
function map<T, U, E>(result: Result<T, E>, fn: (value: T) => U): Result<U, E> {
  return result.ok ? ok(fn(result.value)) : result;
}

function andThen<T, U, E>(result: Result<T, E>, fn: (value: T) => Result<U, E>): Result<U, E> {
  return result.ok ? fn(result.value) : result;
}

// Chain steps. Any failure skips the rest.
function sqrt(n: number): Result<number, ParseError> {
  return n < 0 ? err({ kind: "not-a-number", input: String(n) }) : ok(Math.sqrt(n));
}

const pipeline = (input: string) => map(andThen(parseNumber(input), sqrt), (n) => n.toFixed(2));
console.log(pipeline("16"), pipeline("-4"), pipeline(""));

// Turn a function that throws into one that returns a `Result`.
function attempt<T>(fn: () => T): Result<T, Error> {
  try {
    return ok(fn());
  } catch (error) {
    return err(error instanceof Error ? error : new Error(String(error)));
  }
}
const json = attempt(() => JSON.parse('{"a": 1}'));
const broken = attempt(() => JSON.parse("{"));
console.log(json.ok, broken.ok);

// Collect a list of results into one: all values, or the first error.
function all<T, E>(results: Result<T, E>[]): Result<T[], E> {
  const values: T[] = [];
  for (const result of results) {
    if (!result.ok) return result;
    values.push(result.value);
  }
  return ok(values);
}
console.log(all(["1", "2", "3"].map(parseNumber)));
console.log(all(["1", "x", "3"].map(parseNumber)));

// Use `match`-style handling when you want an expression.
function describe(result: Result<number, ParseError>): string {
  if (result.ok) return `value ${result.value}`;
  switch (result.error.kind) {
    case "empty":
      return "nothing given";
    case "not-a-number":
      return `${result.error.input} is not a number`;
  }
}
console.log(describe(parseNumber("7")), "|", describe(parseNumber("")), "|", describe(parseNumber("q")));
```

```console
$ node result-types.ts
parsed 43
failed empty
failed not-a-number
{ ok: true, value: '4.00' } { ok: false, error: { kind: 'not-a-number', input: '-4' } } { ok: false, error: { kind: 'empty' } }
true false
{ ok: true, value: [ 1, 2, 3 ] }
{ ok: false, error: { kind: 'not-a-number', input: 'x' } }
value 7 | nothing given | q is not a number
```

---

[← Previous: Custom Errors](66-custom-errors.md) · [Contents](../README.md) · [Next: Resource Management →](68-resource-management.md)
