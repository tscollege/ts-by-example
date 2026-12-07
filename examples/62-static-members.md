# Static Members

Static members belong to the class itself rather than to its instances. Use them for constants, counters shared by all instances, factory methods, and helpers that do not need an instance. A `static` block runs once when the class is defined, for setup that needs statements.

```ts
class MathUtil {
  // A static field is accessed on the class, not on an instance.
  static readonly TAU = Math.PI * 2;

  // A static method has no `this` instance.
  static clamp(value: number, min: number, max: number): number {
    return Math.min(Math.max(value, min), max);
  }
}
console.log(MathUtil.clamp(15, 0, 10), MathUtil.TAU.toFixed(4));

// Static state is shared by every instance.
class Player {
  static #count = 0; // private static, only visible in this class
  static readonly MAX_PLAYERS = 3;

  readonly id: number;
  name: string;

  constructor(name: string) {
    if (Player.#count >= Player.MAX_PLAYERS) {
      throw new Error("lobby is full");
    }
    this.id = ++Player.#count;
    this.name = name;
  }

  static get count(): number {
    return Player.#count;
  }
}

new Player("Ada");
new Player("Grace");
console.log("players:", Player.count);

// Instances do not have static members, and the compiler knows.
const p = new Player("Linus");
// @ts-expect-error Property 'MAX_PLAYERS' does not exist on type 'Player'. Did you mean to access the static member 'Player.MAX_PLAYERS' instead?
p.MAX_PLAYERS;
try {
  new Player("Fourth");
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// A static factory is a named alternative to the constructor. It can
// have a clear name, return a cached instance, or fail gracefully.
class Color {
  r: number;
  g: number;
  b: number;

  private constructor(r: number, g: number, b: number) {
    this.r = r;
    this.g = g;
    this.b = b;
  }

  static fromRgb(r: number, g: number, b: number): Color {
    return new Color(r, g, b);
  }

  static fromHex(hex: string): Color {
    const value = parseInt(hex.replace("#", ""), 16);
    return new Color((value >> 16) & 255, (value >> 8) & 255, value & 255);
  }

  toString(): string {
    return `rgb(${this.r}, ${this.g}, ${this.b})`;
  }
}
console.log(String(Color.fromHex("#ff8800")), String(Color.fromRgb(1, 2, 3)));
// @ts-expect-error Constructor of class 'Color' is private and only accessible within the class declaration.
new Color(0, 0, 0);

// A `static` block runs once, when the class is created. It can see
// private statics, which makes it good for non-trivial setup.
class Registry {
  static readonly #items = new Map<string, number>();

  static {
    Registry.#items.set("default", 0);
    console.log("registry initialized");
  }

  static register(name: string, value: number): void {
    Registry.#items.set(name, value);
  }

  static get size(): number {
    return Registry.#items.size;
  }
}
Registry.register("custom", 1);
console.log(Registry.size);

// Statics are inherited by subclasses.
class Base {
  static create(): string {
    return `created via ${this.name}`;
  }
}
class Child extends Base {}
console.log(Base.create(), Child.create());

// A singleton: a class with one lazily created instance.
class Config {
  static #instance: Config | undefined;
  readonly values = new Map<string, string>();

  private constructor() {}

  static get instance(): Config {
    return (Config.#instance ??= new Config());
  }
}
Config.instance.values.set("mode", "dark");
console.log(Config.instance.values.get("mode"), Config.instance === Config.instance);
```

```console
$ node static-members.ts
10 6.2832
players: 2
lobby is full
rgb(255, 136, 0) rgb(1, 2, 3)
registry initialized
2
created via Base created via Child
dark true
```

---

[← Previous: Accessors](61-accessors.md) · [Contents](../README.md) · [Next: Iterators →](63-iterators.md)
