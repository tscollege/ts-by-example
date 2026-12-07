# Satisfies

A type annotation has a cost: it replaces the precise type the compiler inferred with the type you wrote. The `satisfies` operator checks that a value matches a type but keeps the more precise inferred type. You get validation without losing information.

```ts
type Color = "red" | "green" | "blue";
type Palette = Record<Color, string | number[]>;

// With an annotation, every property is typed as the full union
// `string | number[]`, so the compiler forgets which is which.
const annotated: Palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  blue: [0, 0, 255],
};
// @ts-expect-error Property 'toUpperCase' does not exist on type 'string | number[]'.
annotated.green.toUpperCase();

// With `satisfies`, the value is checked against `Palette`, but each
// property keeps its own type: `red` is `number[]`, `green` is `string`.
const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  blue: [0, 0, 255],
} satisfies Palette;

console.log(palette.green.toUpperCase());
console.log(palette.red.map((channel) => channel / 255));

// It still catches mistakes: wrong value types, missing keys and
// misspelled keys.
const broken = {
  red: [255, 0, 0],
  green: "#00ff00",
  // @ts-expect-error Type 'boolean' is not assignable to type 'string | number[]'.
  blue: true,
} satisfies Palette;

const typo = {
  red: "#f00",
  green: "#0f0",
  blue: "#00f",
  // @ts-expect-error Object literal may only specify known properties, and 'purple' does not exist in type 'Palette'.
  purple: "#808",
} satisfies Palette;
console.log(Object.keys(broken).length, Object.keys(typo).length);

// A common use is a configuration table where keys are free-form but
// values have a shape. You get checking, and the keys stay literal.
type Route = { path: string; auth?: boolean };

const routes = {
  home: { path: "/" },
  admin: { path: "/admin", auth: true },
} satisfies Record<string, Route>;

type RouteName = keyof typeof routes; // "home" | "admin"
const name: RouteName = "admin";
console.log(routes[name].path, routes.home.path);

// Combine with `as const` to keep literal types and readonly, while
// still checking the shape.
const sizes = ["small", "medium", "large"] as const satisfies readonly string[];
type Size = (typeof sizes)[number]; // "small" | "medium" | "large"
const size: Size = "medium";
console.log(size);

// It also gives contextual typing to callbacks, so parameters need no
// annotations.
type Handlers = Record<string, (input: string) => unknown>;
const handlers = {
  upper: (input) => input.toUpperCase(),
  length: (input) => input.length,
} satisfies Handlers;
console.log(handlers.upper("abc"), handlers.length("abc"));
```

```console
$ node satisfies.ts
#00FF00
[ 1, 0, 0 ]
3 4
/admin /
medium
ABC 3
```

---

[← Previous: Utility Types](52-utility-types.md) · [Contents](../README.md) · [Next: Branded Types →](54-branded-types.md)
