# This

In JavaScript, `this` is decided by how a function is called, not where it is written. That is a rich source of bugs, so TypeScript lets you declare what `this` should be with a fake first parameter named `this`. It exists only for the type checker and is erased from the output.

```ts
// A method that uses `this`. The `this: User` parameter says that
// the method can only be called on a `User`.
interface User {
  name: string;
  greet(this: User): string;
}

const user: User = {
  name: "Ada",
  greet() {
    return `Hi, I'm ${this.name}`;
  },
};
console.log(user.greet());

// Pulling the method off the object loses `this`. The compiler
// catches it, and at runtime it would throw.
const detached = user.greet;
try {
  // @ts-expect-error The 'this' context of type 'void' is not assignable to method's 'this' of type 'User'.
  detached();
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// A standalone function can declare its `this` as well. `call`
// and `apply` set it for a single call, and `bind` returns a new
// function with `this` fixed. All three are type-checked.
interface Named {
  name: string;
}

function hello(this: Named, punctuation: string): string {
  return `Hello, ${this.name}${punctuation}`;
}

console.log(hello.call({ name: "Grace" }, "!"));
console.log(hello.apply({ name: "Linus" }, ["?"]));
const helloAda = hello.bind({ name: "Ada" });
console.log(helloAda("."));

// Arrow functions have no `this` of their own. They use the `this`
// of the surrounding code, which makes them the right choice for
// callbacks inside methods.
const timer = {
  label: "tick",
  start() {
    return [1, 2, 3].map((n) => `${this.label} ${n}`);
  },
};
console.log(timer.start());

// A regular function as the callback would get its own `this`
// (undefined in strict mode) and fail.
const broken = {
  label: "tick",
  start() {
    return [1].map(function (n) {
      // @ts-expect-error 'this' implicitly has type 'any' because it does not have a type annotation.
      return `${this.label} ${n}`;
    });
  },
};
try {
  broken.start();
} catch (error) {
  console.log(error instanceof TypeError ? "TypeError" : error);
}
```

```console
$ node this.ts
Hi, I'm Ada
Cannot read properties of undefined (reading 'name')
Hello, Grace!
Hello, Linus?
Hello, Ada.
[ 'tick 1', 'tick 2', 'tick 3' ]
TypeError
```

---

[← Previous: Recursion](16-recursion.md) · [Contents](../README.md) · [Next: Arrays →](18-arrays.md)
