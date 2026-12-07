# Destructuring

Destructuring unpacks arrays and objects into separate variables in one statement. The compiler types each new variable from the corresponding part of the source, and you can add defaults, renames, and a rest element.

```ts
// Array destructuring picks elements by position.
const [first, second] = ["a", "b", "c"];
console.log(first, second);

// Skip elements with empty slots, and collect the rest into an array.
const [, , third, ...others] = [1, 2, 3, 4, 5];
console.log(third, others);

// Swap two variables without a temporary.
let left = "L";
let right = "R";
[left, right] = [right, left];
console.log(left, right);

// Object destructuring picks properties by name.
const user = { name: "Ada", age: 36, address: { city: "London", zip: "N1" } };
const { name, age } = user;
console.log(name, age);

// Rename with `:`, which is a rename and not a type annotation.
const { name: userName } = user;
console.log(userName);

// Give a default for a missing (undefined) property.
const settings: { nickname?: string } = {};
const { nickname = "none" } = settings;
console.log(nickname);

// Nested patterns reach inside objects.
const {
  address: { city },
} = user;
console.log(city);

// Rest in an object pattern collects the remaining properties.
const { address, ...profile } = user;
console.log(profile, address.zip);

// Parameters can be destructured, which is a popular way to accept
// named arguments. The type goes after the whole pattern.
function describe({ name, age = 0 }: { name: string; age?: number }): string {
  return `${name} (${age})`;
}
console.log(describe({ name: "Grace" }), describe({ name: "Linus", age: 55 }));

// Tuple results are a natural fit for array destructuring.
function minMax(values: number[]): [min: number, max: number] {
  return [Math.min(...values), Math.max(...values)];
}
const [min, max] = minMax([4, 8, 1, 9]);
console.log(min, max);

// Loop variables can be destructured too.
const people = [
  { name: "Ada", langs: ["ts", "go"] },
  { name: "Grace", langs: ["cobol"] },
];
for (const { name, langs: [mainLang] } of people) {
  console.log(name, mainLang);
}

// With array destructuring, TypeScript types the variable as the
// element type, even if the array may be shorter.
const [maybe] = [] as string[];
console.log(maybe);
```

```console
$ node destructuring.ts
a b
3 [ 4, 5 ]
R L
Ada 36
Ada
none
London
{ name: 'Ada', age: 36 } N1
Grace (0) Linus (55)
1 9
Ada ts
Grace cobol
undefined
```

---

[← Previous: Sets](23-sets.md) · [Contents](../README.md) · [Next: Spread →](25-spread.md)
