# Accessors

Accessors are methods that look like properties. A `get` accessor runs when the property is read and a `set` accessor runs when it is assigned. They let you validate input, compute values on demand, and expose read-only views, while callers keep using plain property syntax.

```ts
class Temperature {
  // The backing field is private, so all access goes through the
  // accessors below.
  #celsius = 0;

  // A getter is read like a property: `temp.celsius`.
  get celsius(): number {
    return this.#celsius;
  }

  // A setter can validate. If a getter exists without a matching
  // setter, the property is read-only.
  set celsius(value: number) {
    if (value < -273.15) {
      throw new RangeError("below absolute zero");
    }
    this.#celsius = value;
  }

  // A computed property with both a getter and a setter.
  get fahrenheit(): number {
    return this.#celsius * 1.8 + 32;
  }
  set fahrenheit(value: number) {
    this.celsius = (value - 32) / 1.8;
  }

  // Only a getter: derived and read-only.
  get kelvin(): number {
    return this.#celsius + 273.15;
  }
}

const temp = new Temperature();
temp.celsius = 100;
console.log(temp.fahrenheit, temp.kelvin);

temp.fahrenheit = 32;
console.log(temp.celsius);

// Setters can reject bad values.
try {
  temp.celsius = -300;
} catch (error) {
  console.log(error instanceof RangeError ? error.message : error);
}

// Assigning to a getter-only property is a compile-time error, and a
// `TypeError` in strict mode at runtime.
try {
  // @ts-expect-error Cannot assign to 'kelvin' because it is a read-only property.
  temp.kelvin = 0;
} catch (error) {
  console.log(error instanceof TypeError ? "kelvin is read-only" : error);
}

// A getter can compute lazily and cache.
class Circle {
  radius: number;
  #area: number | undefined;

  constructor(radius: number) {
    this.radius = radius;
  }

  get area(): number {
    if (this.#area === undefined) {
      console.log("computing area");
      this.#area = Math.PI * this.radius ** 2;
    }
    return this.#area;
  }
}
const circle = new Circle(1);
console.log(circle.area.toFixed(3));
console.log(circle.area.toFixed(3));

// The getter and setter may have different types, as long as the
// getter's type is assignable to the setter's type. A common use is
// accepting looser input and exposing a normalized value.
class Timestamp {
  #ms = 0;

  get value(): number {
    return this.#ms;
  }
  set value(input: number | string | Date) {
    this.#ms = new Date(input).getTime();
  }
}
const stamp = new Timestamp();
stamp.value = "1970-01-01T00:00:01Z";
console.log(stamp.value);
stamp.value = new Date(5000);
console.log(stamp.value);

// Object literals can have accessors too.
const counter = {
  _n: 0,
  get next(): number {
    return ++this._n;
  },
};
console.log(counter.next, counter.next);

// Accessors appear on the prototype, so they do not show up in
// `Object.keys` or `console.log` output for the instance.
console.log(Object.keys(temp), "celsius" in temp);
```

```console
$ node accessors.ts
212 373.15
0
below absolute zero
kelvin is read-only
computing area
3.142
3.142
1000
5000
1 2
[] true
```

---

[← Previous: Implements](60-implements.md) · [Contents](../README.md) · [Next: Static Members →](62-static-members.md)
