# Type Predicates

Sometimes the check that narrows a type is too complicated for the compiler to see through, or you want to reuse it. A user-defined type guard is a function whose return type is a type predicate, written `value is Type`. When it returns `true`, the compiler narrows the argument at the call site.

```ts
interface Cat {
  meow(): string;
}
interface Dog {
  bark(): string;
}

// The return type `pet is Cat` is a promise to the compiler: if this
// function returns true, `pet` is a `Cat`. The compiler trusts it, so
// the check inside has to be correct.
function isCat(pet: Cat | Dog): pet is Cat {
  return "meow" in pet;
}

function speak(pet: Cat | Dog): string {
  if (isCat(pet)) {
    return pet.meow(); // Cat
  }
  return pet.bark(); // Dog, narrowed by elimination
}
console.log(speak({ meow: () => "meow" }), speak({ bark: () => "woof" }));

// Guards turn `unknown` data into typed data.
interface User {
  name: string;
  age: number;
}

function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "name" in value &&
    typeof value.name === "string" &&
    "age" in value &&
    typeof value.age === "number"
  );
}

const inputs: unknown[] = [{ name: "Ada", age: 36 }, { name: "Bob" }, "text", null];
for (const input of inputs) {
  if (isUser(input)) {
    console.log(`${input.name} is ${input.age}`);
  } else {
    console.log("not a user");
  }
}

// Guards make `filter` return the narrowed type. `filter` has an
// overload that accepts a type predicate.
const mixed: (string | number)[] = ["a", 1, "b", 2];
function isString(value: unknown): value is string {
  return typeof value === "string";
}
const strings: string[] = mixed.filter(isString);
console.log(strings);

// Since TypeScript 5.5 the compiler infers the predicate for simple
// checks, so common cases need no annotation.
const maybe: (number | undefined)[] = [1, undefined, 3];
const defined: number[] = maybe.filter((n) => n !== undefined);
console.log(defined);

// A guard can narrow in the negative case too. If `isString` returns
// false, `mixed[0]` is known to be the other member.
function double(value: string | number): number {
  return isString(value) ? value.length * 2 : value * 2;
}
console.log(double("abc"), double(4));

// A common mistake: a predicate that lies. The compiler cannot catch
// it. Here `isNumber` is wrong for the empty string.
function isNumberWrong(value: unknown): value is number {
  return !value;
}
console.log(isNumberWrong(""));

// A method can narrow `this`.
class FileEntry {
  isDirectory(): this is DirectoryEntry {
    return this instanceof DirectoryEntry;
  }
}
class DirectoryEntry extends FileEntry {
  children = ["a.txt"];
}
const entry: FileEntry = new DirectoryEntry();
if (entry.isDirectory()) {
  console.log(entry.children);
}
```

```console
$ node type-predicates.ts
meow woof
Ada is 36
not a user
not a user
not a user
[ 'a', 'b' ]
[ 1, 3 ]
6 8
true
[ 'a.txt' ]
```

---

[← Previous: Discriminated Unions](39-discriminated-unions.md) · [Contents](../README.md) · [Next: Assertion Functions →](41-assertion-functions.md)
