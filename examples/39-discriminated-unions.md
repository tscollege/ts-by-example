# Discriminated Unions

A discriminated union is a union of object types that each carry a literal "tag" property, such as `kind` or `type`. Checking the tag tells the compiler exactly which member you have, so every property of that member becomes available. This is the standard way to model data that can be one of several things.

```ts
// Each member has a `kind` literal and its own fields.
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "triangle"; base: number; height: number };

// Switching on the tag narrows `shape` in each case.
function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return (shape.base * shape.height) / 2;
  }
}

const shapes: Shape[] = [
  { kind: "circle", radius: 1 },
  { kind: "rectangle", width: 3, height: 4 },
  { kind: "triangle", base: 6, height: 2 },
];
for (const shape of shapes) {
  console.log(shape.kind, area(shape).toFixed(2));
}

// The tag alone lets you read a field only some members have.
function describe(shape: Shape): string {
  if (shape.kind === "circle") {
    return `circle of radius ${shape.radius}`;
  }
  // @ts-expect-error Property 'radius' does not exist on type '{ kind: "rectangle"; width: number; height: number; } | { kind: "triangle"; base: number; height: number; }'.
  void shape.radius;
  return `polygon with height ${shape.height}`;
}
console.log(describe(shapes[0] as Shape), describe(shapes[1] as Shape));

// A realistic use: modelling an asynchronous request. Impossible
// combinations, like "loading with an error", cannot be written.
type RequestState =
  | { status: "idle" }
  | { status: "loading"; startedAt: number }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function render(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "Click to load";
    case "loading":
      return `Loading since ${state.startedAt}...`;
    case "success":
      return `Got ${state.data.length} items`;
    case "error":
      return `Failed: ${state.message}`;
  }
}
const states: RequestState[] = [
  { status: "idle" },
  { status: "loading", startedAt: 1000 },
  { status: "success", data: ["a", "b"] },
  { status: "error", message: "timeout" },
];
console.log(states.map(render));

// Actions in a reducer are a discriminated union as well.
type Action = { type: "add"; amount: number } | { type: "reset" };

function reduce(total: number, action: Action): number {
  return action.type === "add" ? total + action.amount : 0;
}
const actions: Action[] = [{ type: "add", amount: 5 }, { type: "add", amount: 2 }, { type: "reset" }, { type: "add", amount: 1 }];
console.log(actions.reduce(reduce, 0));

// Pull one member out of a union with `Extract`.
type Circle = Extract<Shape, { kind: "circle" }>;
const unit: Circle = { kind: "circle", radius: 1 };
console.log(unit.radius);

// Get the list of possible tags.
type ShapeKind = Shape["kind"];
const kinds: ShapeKind[] = ["circle", "rectangle", "triangle"];
console.log(kinds);
```

```console
$ node discriminated-unions.ts
circle 3.14
rectangle 12.00
triangle 6.00
circle of radius 1 polygon with height 4
[
  'Click to load',
  'Loading since 1000...',
  'Got 2 items',
  'Failed: timeout'
]
1
1
[ 'circle', 'rectangle', 'triangle' ]
```

---

[← Previous: Narrowing](38-narrowing.md) · [Contents](../README.md) · [Next: Type Predicates →](40-type-predicates.md)
