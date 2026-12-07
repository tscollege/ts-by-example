# String Formatting

Template literals, written with backticks, are the main way to build strings from values. Beyond them, `toFixed`, padding, `node:util`, and the built-in `Intl` objects cover most formatting needs: numbers, currencies, dates, lists, and plurals.

```ts
import { format, inspect } from "node:util";

// Template literals interpolate any expression.
const name = "Ada";
const items: number = 3;
console.log(`${name} has ${items} item${items === 1 ? "" : "s"}`);

// They can span several lines, and keep the line breaks.
console.log(`line one
line two`);

// Fixed decimals. `toFixed` returns a string.
console.log((3.14159).toFixed(2), (2).toFixed(2));

// Align text into columns with padding.
const rows: [string, number][] = [
  ["apples", 3],
  ["kiwis", 12],
];
for (const [label, count] of rows) {
  console.log(`${label.padEnd(8)}|${String(count).padStart(4)}`);
}

// `util.format` uses printf-like placeholders: %s string, %d number,
// %i integer, %j JSON, %o object.
console.log(format("%s is %d years old", "Ada", 36));
console.log(format("data: %j", { ok: true }));

// `util.inspect` is what `console.log` uses for objects. You can
// control its depth and layout.
const nested = { a: { b: { c: { d: 1 } } } };
console.log(inspect(nested, { depth: 0 }));
console.log(inspect(nested, { depth: null, compact: true }));

// `Intl` formats for a locale. Give the locale explicitly so that
// output does not depend on the machine it runs on.
const dollars = new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" });
console.log(dollars.format(1234.5));

console.log(new Intl.NumberFormat("en-US").format(9876543.21));
console.log(new Intl.NumberFormat("en-US", { style: "percent" }).format(0.256));
console.log(new Intl.NumberFormat("en-US", { notation: "compact" }).format(1_234_567));

// Dates. Passing `timeZone` makes the result deterministic.
const moment = new Date("2026-12-25T15:30:00Z");
console.log(
  new Intl.DateTimeFormat("en-US", { dateStyle: "long", timeStyle: "short", timeZone: "UTC" }).format(
    moment,
  ),
);

// Lists, plurals and relative times.
console.log(new Intl.ListFormat("en", { type: "conjunction" }).format(["a", "b", "c"]));

const plural = new Intl.PluralRules("en", { type: "ordinal" });
const suffixes = { one: "st", two: "nd", few: "rd", other: "th" } as const;
for (const n of [1, 2, 3, 4, 11, 22]) {
  console.log(`${n}${suffixes[plural.select(n) as keyof typeof suffixes]}`);
}

const relative = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
console.log(relative.format(-1, "day"), "|", relative.format(3, "hour"));
```

```console
$ node string-formatting.ts
Ada has 3 items
line one
line two
3.14 2.00
apples  |   3
kiwis   |  12
Ada is 36 years old
data: {"ok":true}
{ a: [Object] }
{ a: { b: { c: { d: 1 } } } }
$1,234.50
9,876,543.21
26%
1.2M
December 25, 2026 at 3:30 PM
a, b, and c
1st
2nd
3rd
4th
11th
22nd
yesterday | in 3 hours
```

---

[← Previous: Strings](27-strings.md) · [Contents](../README.md) · [Next: Regular Expressions →](29-regular-expressions.md)
