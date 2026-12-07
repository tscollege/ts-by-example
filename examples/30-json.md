# JSON

`JSON.stringify` turns a value into JSON text and `JSON.parse` turns text back into a value. The catch for TypeScript is that `JSON.parse` returns `any`, because the compiler cannot know what is in the text. Treat parsed data as `unknown` and check it before you trust it.

```ts
// Serialize. The third argument is the indentation.
const user = { name: "Ada", age: 36, tags: ["admin", "dev"], manager: null };
console.log(JSON.stringify(user));
console.log(JSON.stringify(user, null, 2));

// Some values do not survive. `undefined`, functions and symbols are
// dropped from objects, `Date` becomes a string, and `NaN` becomes `null`.
console.log(
  JSON.stringify({ a: undefined, b: () => 1, c: new Date(0), d: NaN, e: new Set([1]) }),
);

// A replacer array picks properties. A replacer function transforms values.
console.log(JSON.stringify(user, ["name", "age"]));
console.log(
  JSON.stringify({ big: 10n }, (_key, value) => (typeof value === "bigint" ? `${value}n` : value)),
);

// An object can control its own JSON by defining `toJSON`.
const temperature = {
  celsius: 21,
  toJSON() {
    return { celsius: this.celsius, fahrenheit: this.celsius * 1.8 + 32 };
  },
};
console.log(JSON.stringify(temperature));

// Parse. The result is `any`, so assign it to `unknown` to make
// yourself check it before using it.
const raw = '{"name":"Grace","age":45}';
const parsed: unknown = JSON.parse(raw);

// A user-defined type guard (see Type Predicates) does the checking.
interface Person {
  name: string;
  age: number;
}

function isPerson(value: unknown): value is Person {
  return (
    typeof value === "object" &&
    value !== null &&
    "name" in value &&
    typeof value.name === "string" &&
    "age" in value &&
    typeof value.age === "number"
  );
}

if (isPerson(parsed)) {
  console.log(parsed.name.toUpperCase(), parsed.age + 1);
}

// Invalid JSON throws a `SyntaxError`.
try {
  JSON.parse("{ not json }");
} catch (error) {
  console.log(error instanceof SyntaxError);
}

// A reviver transforms values while parsing, for example to restore dates.
const withDate = JSON.parse('{"when":"2026-12-25T00:00:00.000Z"}', (key, value) =>
  key === "when" ? new Date(value) : value,
);
console.log(withDate.when.getUTCFullYear());

// Round-tripping is a quick way to make a deep copy of plain data,
// though `structuredClone` is better because it handles more types.
const copy = JSON.parse(JSON.stringify(user));
console.log(copy !== user, copy.tags !== user.tags);
```

```console
$ node json.ts
{"name":"Ada","age":36,"tags":["admin","dev"],"manager":null}
{
  "name": "Ada",
  "age": 36,
  "tags": [
    "admin",
    "dev"
  ],
  "manager": null
}
{"c":"1970-01-01T00:00:00.000Z","d":null,"e":{}}
{"name":"Ada","age":36}
{"big":"10n"}
{"celsius":21,"fahrenheit":69.80000000000001}
GRACE 46
true
2026
true true
```

---

[← Previous: Regular Expressions](29-regular-expressions.md) · [Contents](../README.md) · [Next: Sorting →](31-sorting.md)
