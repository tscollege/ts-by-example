# Functions

Functions are central to TypeScript. You annotate the type of each parameter, and optionally the return type. The compiler checks every call against those annotations.

```ts
// A function declaration. Parameters need types. The return type
// after the parentheses can be left out because the compiler infers
// it, but writing it makes the contract explicit.
function add(a: number, b: number): number {
  return a + b;
}
console.log(add(1, 2));

// Function declarations are hoisted, so you can call them before
// the line where they are defined.
console.log(hoisted());
function hoisted(): string {
  return "I was hoisted";
}

// A function expression assigned to a `const`.
const multiply = function (a: number, b: number): number {
  return a * b;
};

// An arrow function. A single expression body returns its value
// without the `return` keyword.
const subtract = (a: number, b: number): number => a - b;
console.log(multiply(3, 4), subtract(10, 4));

// A function that returns nothing has the return type `void`.
function logMessage(message: string): void {
  console.log(`[log] ${message}`);
}
logMessage("hello");

// To return several values, use a tuple or an object.
function divmod(a: number, b: number): [quotient: number, remainder: number] {
  return [Math.floor(a / b), a % b];
}
const [quotient, remainder] = divmod(17, 5);
console.log(quotient, remainder);

function minMax(nums: number[]) {
  return { min: Math.min(...nums), max: Math.max(...nums) };
}
console.log(minMax([3, 1, 2]));

// The compiler checks the number and types of arguments.
// @ts-expect-error Expected 2 arguments, but got 1.
add(1);
// @ts-expect-error Argument of type 'string' is not assignable to parameter of type 'number'.
add(1, "2");

// A function that never returns normally has the return type `never`.
function fail(message: string): never {
  throw new Error(message);
}
try {
  fail("boom");
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}
```

```console
$ node functions.ts
3
I was hoisted
12 6
[log] hello
3 2
{ min: 1, max: 3 }
boom
```

---

[← Previous: For Of and For In](09-for-of-and-for-in.md) · [Contents](../README.md) · [Next: Optional and Default Parameters →](11-optional-and-default-parameters.md)
