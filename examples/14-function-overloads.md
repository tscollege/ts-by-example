# Function Overloads

Some JavaScript functions behave differently depending on the arguments they get, and the return type depends on them too. An overloaded function lists several call signatures, followed by one implementation that handles all of them. Callers see only the overload signatures, never the implementation signature.

```ts
// Three overload signatures: no body, just the shape of a valid call.
function double(value: number): number;
function double(value: string): string;
function double(value: number[]): number[];

// The implementation signature has to be compatible with every
// overload. It is not visible to callers.
function double(value: number | string | number[]): number | string | number[] {
  if (typeof value === "number") return value * 2;
  if (typeof value === "string") return value + value;
  return value.map((n) => n * 2);
}

// The compiler picks the first matching overload and uses its return
// type, so each result has the precise type, not the wide union.
const a: number = double(21);
const b: string = double("ab");
const c: number[] = double([1, 2, 3]);
console.log(a, b, c);

// A call that matches no overload is rejected. We hide it in a
// function that is never called because the implementation would
// throw at runtime.
function unused() {
  // @ts-expect-error No overload matches this call.
  double(true);
}
void unused;

// Overloads can also express different argument counts.
function makeDate(timestamp: number): Date;
function makeDate(year: number, month: number, day: number): Date;
function makeDate(yearOrTimestamp: number, month?: number, day?: number): Date {
  if (month === undefined || day === undefined) {
    return new Date(yearOrTimestamp);
  }
  return new Date(Date.UTC(yearOrTimestamp, month - 1, day));
}
console.log(makeDate(0).toISOString());
console.log(makeDate(2026, 12, 25).toISOString());

// Literal types make overloads select a return type by argument.
function read(kind: "text"): string;
function read(kind: "bytes"): Uint8Array;
function read(kind: "text" | "bytes"): string | Uint8Array {
  const text = "hello";
  return kind === "text" ? text : new TextEncoder().encode(text);
}
console.log(read("text"));
console.log(read("bytes"));
```

```console
$ node function-overloads.ts
42 abab [ 2, 4, 6 ]
1970-01-01T00:00:00.000Z
2026-12-25T00:00:00.000Z
hello
Uint8Array(5) [ 104, 101, 108, 108, 111 ]
```

Reach for overloads only when a union type or a generic function cannot describe the relationship. They are harder to read and the implementation body is not checked as strictly against them.

---

[← Previous: Function Types](13-function-types.md) · [Contents](../README.md) · [Next: Closures →](15-closures.md)
