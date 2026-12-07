# Union Types

A union type `A | B` describes a value that is either an `A` or a `B`. Unions are everywhere in TypeScript: optional values are `T | undefined`, functions accept "a string or a list of strings", and results are "a value or an error". The compiler only lets you do what is valid for every member until you narrow it.

```ts
// A value that is a number or a string.
function format(id: number | string): string {
  // Only operations that work on both are allowed on `id` here.
  // `toString` exists on both numbers and strings.
  return `#${id.toString()}`;
}
console.log(format(42), format("abc"));

// To use members that exist on only one side, narrow the union first.
function pad(id: number | string): string {
  if (typeof id === "number") {
    return id.toFixed(0).padStart(5, "0"); // `id` is a number here
  }
  return id.padStart(5, "0"); // and a string here
}
console.log(pad(42), pad("ab"));

// Without narrowing, the compiler stops you.
function broken(id: number | string) {
  // @ts-expect-error Property 'toFixed' does not exist on type 'string | number'.
  return id.toFixed(2);
}
void broken;

// A union with `undefined` or `null` is how absent values are typed.
function firstWord(text: string | undefined): string {
  return text?.split(" ")[0] ?? "";
}
console.log(JSON.stringify([firstWord("hello world"), firstWord(undefined)]));

// Unions of arrays versus arrays of unions are different things.
const oneKind: string[] | number[] = [1, 2, 3];
const mixedKinds: (string | number)[] = [1, "two", 3];
console.log(oneKind, mixedKinds);

// Unions of object types. Only the shared properties are accessible.
type Cat = { name: string; meows: boolean };
type Dog = { name: string; barks: boolean };

function label(pet: Cat | Dog): string {
  // `name` is in both, so it is allowed without narrowing.
  return pet.name;
}
console.log(label({ name: "Tom", meows: true }), label({ name: "Rex", barks: true }));

// A union of literal types works like a lightweight enum.
type Direction = "north" | "south" | "east" | "west";
const opposite: Record<Direction, Direction> = {
  north: "south",
  south: "north",
  east: "west",
  west: "east",
};
console.log(opposite.north);

// Unions of function types accept only what all of them accept.
type Parser = ((text: string) => number) | ((text: string) => boolean);
const parsers: Parser[] = [(t) => t.length, (t) => t === "yes"];
console.log(parsers.map((p) => p("yes")));

// The type of a union of the parts of a tuple or array.
const colors = ["red", "green"] as const;
type Color = (typeof colors)[number];
const c: Color = "green";
console.log(c);
```

```console
$ node union-types.ts
#42 #abc
00042 000ab
["hello",""]
[ 1, 2, 3 ] [ 1, 'two', 3 ]
Tom Rex
south
[ 3, true ]
green
```

---

[← Previous: Interfaces](35-interfaces.md) · [Contents](../README.md) · [Next: Intersection Types →](37-intersection-types.md)
