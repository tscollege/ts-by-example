# Rest Parameters

A rest parameter collects any number of trailing arguments into an array. It is how you write variadic functions. The same `...` syntax in a call spreads an array into separate arguments.

```ts
// `...nums` collects the arguments into a `number[]`. The rest
// parameter must be last and its type must be an array type.
function sum(...nums: number[]): number {
  return nums.reduce((total, n) => total + n, 0);
}
console.log(sum());
console.log(sum(1, 2, 3));

// Spreading an array in the call passes its elements as arguments.
const values = [4, 5, 6];
console.log(sum(...values));
console.log(sum(1, ...values, 7));

// Fixed parameters can come before the rest parameter.
function log(level: string, ...parts: unknown[]): void {
  console.log(`[${level}]`, ...parts);
}
log("info", "listening on port", 8080);
log("warn");

// A rest parameter can also have a tuple type. That describes exactly
// which arguments are allowed, including their names and positions.
function describe(...args: [name: string, age: number]): string {
  const [name, age] = args;
  return `${name} is ${age}`;
}
console.log(describe("Ada", 36));

// A tuple with optional and rest elements.
function request(...args: [method: "GET" | "POST", url: string, body?: string]): string {
  const [method, url, body] = args;
  return `${method} ${url}${body ? ` (${body.length} bytes)` : ""}`;
}
console.log(request("GET", "/users"));
console.log(request("POST", "/users", '{"name":"Ada"}'));

// An array of unknown length cannot be spread into fixed parameters,
// but a tuple of known length can.
const pair = ["Grace", 45] as const;
console.log(describe(...pair));

const mixed: (string | number)[] = ["Grace", 45];
// @ts-expect-error A spread argument must either have a tuple type or be passed to a rest parameter.
describe(...mixed);

// The built-in `Math.max` is variadic, so spreading is how you use
// it on an array.
console.log(Math.max(...values));
```

```console
$ node rest-parameters.ts
0
6
15
23
[info] listening on port 8080
[warn]
Ada is 36
GET /users
POST /users (14 bytes)
Grace is 45
6
```

---

[← Previous: Optional and Default Parameters](11-optional-and-default-parameters.md) · [Contents](../README.md) · [Next: Function Types →](13-function-types.md)
