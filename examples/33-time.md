# Time

The `Date` object represents a single moment in time as milliseconds since 1970-01-01T00:00:00Z. It has well-known quirks: months count from zero, parsing varies for non-ISO strings, and local time zones leak in. A few habits keep it manageable, chiefly working in UTC and storing timestamps as ISO strings.

```ts
// A `Date` wraps a millisecond timestamp.
const epoch = new Date(0);
console.log(epoch.toISOString(), epoch.getTime());

// Parse ISO 8601 strings, which end in `Z` for UTC. Other formats
// depend on the engine and on the local time zone, so avoid them.
const christmas = new Date("2026-12-25T10:30:00Z");
console.log(christmas.toISOString());

// Build a date from parts in UTC. Months start at zero: 11 is December.
const fromParts = new Date(Date.UTC(2026, 11, 25, 10, 30));
console.log(fromParts.getTime() === christmas.getTime());

// Read the parts. The UTC getters avoid time zone differences.
console.log(
  christmas.getUTCFullYear(),
  christmas.getUTCMonth(),
  christmas.getUTCDate(),
  christmas.getUTCDay(),
);

// Date arithmetic works on milliseconds.
const MS_PER_DAY = 24 * 60 * 60 * 1000;
const nextWeek = new Date(christmas.getTime() + 7 * MS_PER_DAY);
console.log(nextWeek.toISOString());

// The difference of two dates is a number of milliseconds.
const newYear = new Date("2027-01-01T00:00:00Z");
console.log(Math.round((newYear.getTime() - christmas.getTime()) / MS_PER_DAY), "days");

// Setters change the date in place and handle overflow. Day 0 is the
// last day of the previous month, a trick for "last day of month".
const lastOfFebruary = new Date(Date.UTC(2028, 2, 0));
console.log(lastOfFebruary.getUTCDate());

// Compare with their timestamps. `<` and `>` work, `===` does not.
console.log(epoch < christmas, new Date(0) === new Date(0), +new Date(0) === +new Date(0));

// An invalid date is a `Date` whose time is `NaN`.
const invalid = new Date("not a date");
console.log(Number.isNaN(invalid.getTime()), String(invalid));

// Format with `Intl`, giving the locale and time zone explicitly.
const formatter = new Intl.DateTimeFormat("en-US", {
  weekday: "long",
  year: "numeric",
  month: "long",
  day: "numeric",
  timeZone: "America/New_York",
});
console.log(formatter.format(christmas));

// To measure elapsed time, use `performance.now()`, which is
// monotonic and unaffected by clock changes. `Date.now()` is the
// current timestamp.
const start = performance.now();
let sum = 0;
for (let i = 0; i < 1_000_000; i++) sum += i;
const elapsed = performance.now() - start;
console.log(sum, elapsed >= 0, Date.now() > christmas.getTime() - 10 * 365 * MS_PER_DAY);
```

```console
$ node time.ts
1970-01-01T00:00:00.000Z 0
2026-12-25T10:30:00.000Z
true
2026 11 25 5
2027-01-01T10:30:00.000Z
7 days
29
true false true
true Invalid Date
Friday, December 25, 2026
499999500000 true true
```

A new date and time API called `Temporal` fixes most of these problems and the TypeScript library types already describe it, but runtimes are still rolling it out, so this book sticks to `Date`.

---

[← Previous: Numbers](32-numbers.md) · [Contents](../README.md) · [Next: Type Aliases →](34-type-aliases.md)
