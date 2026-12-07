# Abstract Classes

An abstract class is a base class that cannot be instantiated on its own. It can contain real, shared code along with `abstract` members that every concrete subclass must provide. Use it when subclasses share an algorithm but differ in some steps.

```ts
abstract class Report {
  // An abstract member has a signature and no body. Subclasses must
  // implement it, and the compiler enforces that.
  abstract readonly title: string;
  abstract body(): string;

  // Concrete members are inherited as they are. This is the "template
  // method" pattern: the skeleton is fixed here and the steps vary.
  render(): string {
    return [this.header(), this.body(), this.footer()].join("\n");
  }

  protected header(): string {
    return `== ${this.title} ==`;
  }

  protected footer(): string {
    return "-- end --";
  }
}

class SalesReport extends Report {
  readonly title = "Sales";

  body(): string {
    return "Total: $1,000";
  }
}

class StaffReport extends Report {
  readonly title = "Staff";

  body(): string {
    return "12 people";
  }

  // A subclass can refine an inherited step.
  protected override footer(): string {
    return "-- confidential --";
  }
}

console.log(new SalesReport().render());
console.log(new StaffReport().render());

// The abstract class cannot be constructed.
// @ts-expect-error Cannot create an instance of an abstract class.
new Report();

// A subclass that forgets an abstract member is an error too.
// @ts-expect-error Non-abstract class 'EmptyReport' does not implement inherited abstract member body from class 'Report'.
class EmptyReport extends Report {
  readonly title = "Empty";
}
void EmptyReport;

// The abstract type is perfectly good as a type for variables,
// parameters and collections.
const reports: Report[] = [new SalesReport(), new StaffReport()];
console.log(reports.map((r) => r.title));

// `abstract` exists only for the compiler. At runtime `Report` is a
// normal class, so nothing stops JavaScript callers from using `new`.
// A defensive check in the constructor can enforce it there too.
abstract class Shape {
  constructor() {
    if (new.target === Shape) {
      throw new TypeError("Shape is abstract");
    }
  }
  abstract area(): number;
}
class Square extends Shape {
  size: number;
  constructor(size: number) {
    super();
    this.size = size;
  }
  area(): number {
    return this.size ** 2;
  }
}
console.log(new Square(4).area());

// A parameter typed with `abstract new` accepts abstract classes.
function describeClass(Class: abstract new () => Report): string {
  return Class.name;
}
console.log(describeClass(Report), describeClass(SalesReport));
```

```console
$ node abstract-classes.ts
== Sales ==
Total: $1,000
-- end --
== Staff ==
12 people
-- confidential --
[ 'Sales', 'Staff' ]
16
Report SalesReport
```

---

[← Previous: Inheritance](58-inheritance.md) · [Contents](../README.md) · [Next: Implements →](60-implements.md)
