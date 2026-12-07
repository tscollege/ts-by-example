# Objects

Objects are bags of named properties. TypeScript types them structurally: an object type describes the properties a value must have, and any value with those properties fits, whatever it was created from. You can write the type inline, as below, or give it a name with a [type alias](34-type-aliases.md) or an [interface](35-interfaces.md).

```ts
// An object type lists property names and their types.
const user: { name: string; age: number } = { name: "Ada", age: 36 };
console.log(user.name, user["age"]);

// Optional properties end in `?` and may be missing. Their type is
// `T | undefined`. `readonly` properties cannot be reassigned.
type Account = {
  readonly id: number;
  email: string;
  nickname?: string;
};

const account: Account = { id: 1, email: "ada@example.com" };
account.email = "ada@new.example.com";
// @ts-expect-error Cannot assign to 'id' because it is a read-only property.
account.id = 2;
console.log(account.nickname ?? "no nickname");

// Object literals are checked for extra properties, which catches typos.
// @ts-expect-error Object literal may only specify known properties, but 'emial' does not exist in type 'Account'. Did you mean to write 'email'?
const typo: Account = { id: 3, emial: "x@example.com" };

// But the check applies to fresh literals only. A variable with extra
// properties is accepted, because it still has everything `Account`
// asks for. This is structural typing.
const extra = { id: 4, email: "g@example.com", admin: true };
const fromVariable: Account = extra;
console.log(fromVariable.id);

// Shorthand properties, computed keys, and methods.
const key = "level";
const level = 3;
const game = {
  level,
  [key + "Name"]: "Boss",
  describe() {
    return `level ${this.level}`;
  },
};
console.log(game.describe(), game);

// Check whether a property exists with `in`, remove it with `delete`.
const flags: { debug?: boolean; verbose?: boolean } = { debug: true, verbose: false };
console.log("debug" in flags, "quiet" in flags);
delete flags.debug;
console.log(flags);

// Static helpers on `Object`.
const point = { x: 1, y: 2 };
console.log(Object.keys(point), Object.values(point));
console.log(Object.entries(point));
console.log(Object.fromEntries([["a", 1], ["b", 2]]));

// Group items into an object by a computed key.
const words = ["apple", "avocado", "banana", "blueberry", "cherry"];
console.log(Object.groupBy(words, (word) => word[0] as string));

// Objects are references, so assignment copies the reference.
// Use spread (see the Spread example) for a shallow copy.
const original = { n: 1 };
const alias = original;
alias.n = 2;
const copy = { ...original };
console.log(original.n, original === alias, original === copy);

// The two names for "no object" are `null` and `undefined`. Use `?.`
// to read through them safely.
const maybe: { inner?: { value: number } } = {};
console.log(maybe.inner?.value);
```

```console
$ node objects.ts
Ada 36
no nickname
4
level 3 { level: 3, levelName: 'Boss', describe: [Function: describe] }
true false
{ verbose: false }
[ 'x', 'y' ] [ 1, 2 ]
[ [ 'x', 1 ], [ 'y', 2 ] ]
{ a: 1, b: 2 }
[Object: null prototype] {
  a: [ 'apple', 'avocado' ],
  b: [ 'banana', 'blueberry' ],
  c: [ 'cherry' ]
}
2 true false
undefined
```

---

[← Previous: Tuples](19-tuples.md) · [Contents](../README.md) · [Next: Index Signatures →](21-index-signatures.md)
