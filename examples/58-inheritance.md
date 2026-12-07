# Inheritance

A class can extend another with `extends`, inheriting its fields and methods. The subclass can add its own and override the parent's. A subclass instance can be used wherever the parent type is expected, which is how polymorphism works.

```ts
class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  speak(): string {
    return `${this.name} makes a sound`;
  }

  describe(): string {
    return `I am ${this.name}`;
  }
}

class Dog extends Animal {
  tricks: string[];

  constructor(name: string, tricks: string[] = []) {
    // `super(...)` runs the parent's constructor. It must be called
    // before `this` is used.
    super(name);
    this.tricks = tricks;
  }

  // `override` states that this replaces a parent method. The compiler
  // checks that a parent method of that name exists.
  override speak(): string {
    return `${this.name} barks`;
  }

  // `super.method()` calls the parent's version.
  override describe(): string {
    return `${super.describe()} and I know ${this.tricks.length} tricks`;
  }
}

class Cat extends Animal {
  override speak(): string {
    return `${this.name} meows`;
  }
}

const animals: Animal[] = [new Animal("Generic"), new Dog("Rex", ["sit", "roll"]), new Cat("Tom")];
for (const animal of animals) {
  // Each call runs the most specific version.
  console.log(animal.speak());
}
console.log(animals[1]?.describe());

// A `Dog` is an `Animal`, but an `Animal` is not necessarily a `Dog`.
const rex = new Dog("Rex");
const asAnimal: Animal = rex;
// @ts-expect-error Property 'tricks' does not exist on type 'Animal'.
asAnimal.tricks;
console.log(asAnimal instanceof Dog, asAnimal instanceof Animal, asAnimal instanceof Cat);

// Narrow back down with `instanceof`.
function showTricks(animal: Animal): string {
  return animal instanceof Dog ? animal.tricks.join(", ") || "none" : "not a dog";
}
console.log(showTricks(new Dog("Fido", ["fetch"])), showTricks(new Cat("Kit")));

// `override` catches typos. Without it, `speek` would silently
// become a brand new method.
class Parrot extends Animal {
  // @ts-expect-error This member cannot have an 'override' modifier because it is not declared in the base class 'Animal'.
  override speek(): string {
    return "squawk";
  }
}
void Parrot;

// `protected` members are visible to subclasses.
class Base {
  protected secret = "base secret";
}
class Derived extends Base {
  reveal(): string {
    return this.secret;
  }
}
console.log(new Derived().reveal());

// Prefer composition when classes only share code and do not model
// "is a". An `Engine` is not a `Car`, but a car has an engine.
class Engine {
  start(): string {
    return "vroom";
  }
}
class Car {
  engine = new Engine();
  drive(): string {
    return this.engine.start();
  }
}
console.log(new Car().drive());
```

```console
$ node inheritance.ts
Generic makes a sound
Rex barks
Tom meows
I am Rex and I know 2 tricks
true true false
fetch not a dog
base secret
vroom
```

---

[← Previous: Access Modifiers](57-access-modifiers.md) · [Contents](../README.md) · [Next: Abstract Classes →](59-abstract-classes.md)
