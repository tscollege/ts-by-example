# Template Literal Types

Template literal types use the backtick syntax at the type level to build string types from other string types. Unions in a template multiply out, so a few lines can describe hundreds of valid strings. Combined with `infer`, they parse strings too.

```ts
// Join literal types into a new literal type.
type Greeting = `Hello, ${string}!`;
const ok: Greeting = "Hello, Ada!";
// @ts-expect-error Type '"Goodbye, Ada!"' is not assignable to type '`Hello, ${string}!`'.
const bad: Greeting = "Goodbye, Ada!";
console.log(ok, bad);

// A union inside a template produces every combination.
type Vertical = "top" | "bottom";
type Horizontal = "left" | "right";
type Corner = `${Vertical}-${Horizontal}`;
// "top-left" | "top-right" | "bottom-left" | "bottom-right"
const corner: Corner = "bottom-right";
console.log(corner);

// Four built-in helpers change case: Uppercase, Lowercase,
// Capitalize, and Uncapitalize.
type EventName<T extends string> = `on${Capitalize<T>}`;
const handler: EventName<"click" | "hover"> = "onHover";
console.log(handler);

type Shout = Uppercase<"quiet">; // "QUIET"
const loud: Shout = "QUIET";
console.log(loud);

// Primitives other than string may appear in templates too.
type Pixels = `${number}px`;
const width: Pixels = "120px";
const height: Pixels = `${2 * 50}px`;
console.log(width, height);

// Build the names of an API from a model. Here every property
// becomes a pair of event names.
type Model = { name: string; age: number };
type ChangeEvents = `${keyof Model & string}Changed`;
const event: ChangeEvents = "ageChanged";
console.log(event);

// Pattern match with `infer` to parse a string type.
type Params<Path extends string> = Path extends `${string}:${infer Param}/${infer Rest}`
  ? Param | Params<`/${Rest}`>
  : Path extends `${string}:${infer Param}`
    ? Param
    : never;

type RouteParams = Params<"/users/:userId/posts/:postId">; // "userId" | "postId"

function route<P extends string>(path: P, params: Record<Params<P>, string>): string {
  return path.replace(/:(\w+)/g, (_, name: string) => (params as Record<string, string>)[name] ?? "");
}
console.log(route("/users/:userId/posts/:postId", { userId: "7", postId: "42" }));
// @ts-expect-error Property 'postId' is missing in type '{ userId: string; }' but required in type 'Record<"postId" | "userId", string>'.
route("/users/:userId/posts/:postId", { userId: "7" });

// Convert snake_case to camelCase at the type level.
type CamelCase<S extends string> = S extends `${infer Head}_${infer Tail}`
  ? `${Head}${CamelCase<Capitalize<Tail>>}`
  : S;
const camel: CamelCase<"user_first_name"> = "userFirstName";
console.log(camel);

// Pull a string apart into characters.
type Chars<S extends string> = S extends `${infer Head}${infer Tail}` ? [Head, ...Chars<Tail>] : [];
const letters: Chars<"abc"> = ["a", "b", "c"];
console.log(letters);

// New in TypeScript 7: inference works on whole Unicode code points,
// so an emoji is one character instead of two UTF-16 halves. Earlier
// versions inferred "\ud83d" and "\ude00abc" here.
type HeadTail<S> = S extends `${infer Head}${infer Tail}` ? [Head, Tail] : never;
const emoji: HeadTail<"😀abc"> = ["😀", "abc"];
console.log(emoji);
```

```console
$ node template-literal-types.ts
Hello, Ada! Goodbye, Ada!
bottom-right
onHover
QUIET
120px 100px
ageChanged
/users/7/posts/42
userFirstName
[ 'a', 'b', 'c' ]
[ '😀', 'abc' ]
```

---

[← Previous: Mapped Types](50-mapped-types.md) · [Contents](../README.md) · [Next: Utility Types →](52-utility-types.md)
