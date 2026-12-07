# Switch

A `switch` statement compares one value against several `case` labels. Combined with a union of literal types, it lets the compiler check that you handled every possibility.

```ts
type Day = "mon" | "tue" | "wed" | "thu" | "fri" | "sat" | "sun";

function kind(day: Day): string {
  switch (day) {
    // Several labels can share one body.
    case "sat":
    case "sun":
      return "weekend";
    case "fri":
      return "almost weekend";
    // No `default` is needed here. Every `Day` is covered, so the
    // compiler knows the function always returns a string.
    default:
      return "weekday";
  }
}

console.log(kind("sun"), "|", kind("fri"), "|", kind("tue"));

// Cases do not need to be constants. They are compared with `===`,
// in order, from top to bottom.
function describe(value: unknown): string {
  switch (typeof value) {
    case "number":
      return `number ${value.toFixed(1)}`;
    case "string":
      return `string of length ${value.length}`;
    case "boolean":
      return value ? "yes" : "no";
    default:
      return "something else";
  }
}

console.log(describe(3), "|", describe("hello"), "|", describe(false), "|", describe(null));

// Without `break` or `return`, execution falls through into the
// next case. This is rarely what you want, which is why many style
// guides forbid it (`noFallthroughCasesInSwitch` makes tsc complain).
function stars(level: 1 | 2 | 3): string {
  let out = "";
  switch (level) {
    case 3:
      out += "*";
    // falls through on purpose
    case 2:
      out += "*";
    // falls through on purpose
    case 1:
      out += "*";
  }
  return out;
}
console.log(stars(1), stars(2), stars(3));

// `switch (true)` lets you use arbitrary conditions as cases.
function size(bytes: number): string {
  switch (true) {
    case bytes < 1024:
      return `${bytes} B`;
    case bytes < 1024 * 1024:
      return `${(bytes / 1024).toFixed(1)} KiB`;
    default:
      return `${(bytes / 1024 / 1024).toFixed(1)} MiB`;
  }
}
console.log(size(512), size(2048), size(5 * 1024 * 1024));
```

```console
$ node switch.ts
weekend | almost weekend | weekday
number 3.0 | string of length 5 | no | something else
* ** ***
512 B 2.0 KiB 5.0 MiB
```

The [Never and Exhaustiveness](43-never-and-exhaustiveness.md) example shows how to make the compiler fail when a new union member is added but a `switch` is not updated.

---

[← Previous: If/Else](06-if-else.md) · [Contents](../README.md) · [Next: For →](08-for.md)
