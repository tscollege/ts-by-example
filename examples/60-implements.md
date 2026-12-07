# Implements

An interface describes what something can do. A class says it provides that behavior with `implements`, and the compiler checks every member. A class can implement several interfaces, which is how TypeScript models "can do these things" without needing multiple inheritance.

```ts
interface Printable {
  print(): string;
}

interface Comparable<T> {
  compareTo(other: T): number;
}

// `implements` is a checklist. The class is verified against it.
class Version implements Printable, Comparable<Version> {
  major: number;
  minor: number;

  constructor(major: number, minor: number) {
    this.major = major;
    this.minor = minor;
  }

  print(): string {
    return `v${this.major}.${this.minor}`;
  }

  compareTo(other: Version): number {
    return this.major - other.major || this.minor - other.minor;
  }
}

const versions = [new Version(2, 1), new Version(1, 9), new Version(2, 0)];
versions.sort((a, b) => a.compareTo(b));
console.log(versions.map((v) => v.print()));

// A missing or wrong member is reported on the class.
// @ts-expect-error Class 'Broken' incorrectly implements interface 'Printable'.
class Broken implements Printable {}
void Broken;

// Code can depend on the interface instead of the class. Any object
// that fits works, whether or not it uses `implements`.
function printAll(items: Printable[]): string {
  return items.map((item) => item.print()).join(", ");
}
console.log(printAll([new Version(1, 0), { print: () => "custom" }]));

// Important: `implements` only checks. It does not give the class
// members their types. Method parameters are not inferred from the
// interface, so they need their own annotations.
interface Greeter {
  greet(name: string): string;
}
class Polite implements Greeter {
  // @ts-expect-error Parameter 'name' implicitly has an 'any' type.
  greet(name) {
    return `Good day, ${name}`;
  }
}
console.log(new Polite().greet("Ada"));

// Interfaces can extend each other, and a class can implement the result.
interface Entity {
  readonly id: number;
}
interface Timestamped {
  createdAt: Date;
}
interface Record2 extends Entity, Timestamped {}

class Note implements Record2 {
  readonly id: number;
  createdAt = new Date(0);
  constructor(id: number) {
    this.id = id;
  }
}
console.log(new Note(7));

// A class can implement a type alias for an object type, too.
type Disposable2 = { dispose(): void };
class Handle implements Disposable2 {
  dispose(): void {
    console.log("disposed");
  }
}
new Handle().dispose();

// Interfaces are erased. There is no runtime check that a class
// implements one, so `instanceof Printable` is not possible. Use a
// type guard when you need to test at runtime.
function isPrintable(value: unknown): value is Printable {
  return typeof value === "object" && value !== null && "print" in value && typeof value.print === "function";
}
console.log(isPrintable(new Version(1, 0)), isPrintable({}));
```

```console
$ node implements.ts
[ 'v1.9', 'v2.0', 'v2.1' ]
v1.0, custom
Good day, Ada
Note { id: 7, createdAt: 1970-01-01T00:00:00.000Z }
disposed
true false
```

---

[← Previous: Abstract Classes](59-abstract-classes.md) · [Contents](../README.md) · [Next: Accessors →](61-accessors.md)
