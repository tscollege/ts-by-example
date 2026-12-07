# Classes

A class is a blueprint for objects: it bundles data (fields) and behavior (methods) and creates instances with `new`. In TypeScript the class also becomes a type, and fields must be declared with a type and set up properly, which the compiler enforces.

```ts
class Counter {
  // Fields are declared in the class body, with a type. A field with
  // an initializer gets its type from it, so no annotation is needed.
  count = 0;

  // A field with no initializer must be assigned in the constructor,
  // otherwise `strictPropertyInitialization` reports an error.
  readonly name: string;

  constructor(name: string, start = 0) {
    this.name = name;
    this.count = start;
  }

  // Methods go on the prototype and see the instance as `this`.
  increment(by = 1): this {
    this.count += by;
    return this; // returning `this` allows chaining
  }

  toString(): string {
    return `${this.name}=${this.count}`;
  }
}

const hits = new Counter("hits");
hits.increment().increment(5);
console.log(hits.count, String(hits));

// The class name is a type that describes its instances.
function report(counter: Counter): string {
  return `counter ${counter.name} is at ${counter.count}`;
}
console.log(report(hits));

// Instances are independent.
const other = new Counter("other", 100);
console.log(other.count, hits.count);

// The compiler checks the pieces.
// @ts-expect-error Cannot assign to 'name' because it is a read-only property.
hits.name = "renamed";
// @ts-expect-error Expected 1-2 arguments, but got 0.
new Counter();

// A field that is never initialized is an error.
class Broken {
  // @ts-expect-error Property 'value' has no initializer and is not definitely assigned in the constructor.
  value: number;
}
void Broken;

// A class is structurally typed. Any object with the same shape
// can be used where the class type is expected.
const lookalike = { name: "fake", count: 3, increment: () => lookalike, toString: () => "fake" };
console.log(report(lookalike));

// Classes can be generic.
class Stack<T> {
  #items: T[] = [];

  push(item: T): void {
    this.#items.push(item);
  }

  pop(): T | undefined {
    return this.#items.pop();
  }

  get size(): number {
    return this.#items.length;
  }
}

const stack = new Stack<string>();
stack.push("a");
stack.push("b");
console.log(stack.pop(), stack.size);

// Methods used as callbacks lose `this`. Use an arrow function field
// when a method will be passed around.
class Button {
  label = "OK";
  handleClick = () => `clicked ${this.label}`;
}
const { handleClick } = new Button();
console.log(handleClick());

// `instanceof` checks at runtime.
console.log(hits instanceof Counter, lookalike instanceof Counter);
```

```console
$ node classes.ts
6 hits=6
counter hits is at 6
100 6
counter fake is at 3
b 1
clicked OK
true false
```

---

[← Previous: Enums](55-enums.md) · [Contents](../README.md) · [Next: Access Modifiers →](57-access-modifiers.md)
