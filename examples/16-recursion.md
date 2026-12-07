# Recursion

A function can call itself. Recursion is a good fit for data that is itself nested: trees, directories, and JSON. TypeScript also supports recursive types, so the data structure and the function that walks it can be described together.

```ts
// A classic. Recursive functions should have an explicit return
// type, because the compiler cannot always infer it from a body
// that refers to itself.
function factorial(n: number): number {
  return n <= 1 ? 1 : n * factorial(n - 1);
}
console.log(factorial(10));

// Naive Fibonacci repeats work. A `Map` keeps results we have seen.
function fib(n: number, memo = new Map<number, number>()): number {
  if (n < 2) return n;
  const known = memo.get(n);
  if (known !== undefined) return known;
  const result = fib(n - 1, memo) + fib(n - 2, memo);
  memo.set(n, result);
  return result;
}
console.log(fib(50));

// A recursive type: a tree node contains more tree nodes.
type Tree = { name: string; children: Tree[] };

const tree: Tree = {
  name: "root",
  children: [
    { name: "a", children: [{ name: "a1", children: [] }] },
    { name: "b", children: [] },
  ],
};

function print(node: Tree, depth = 0): void {
  console.log("  ".repeat(depth) + node.name);
  for (const child of node.children) {
    print(child, depth + 1);
  }
}
print(tree);

function count(node: Tree): number {
  return 1 + node.children.reduce((total, child) => total + count(child), 0);
}
console.log("nodes:", count(tree));

// A type may refer to itself directly: a nested array of numbers.
type Nested = number | Nested[];

function flatten(value: Nested): number[] {
  return typeof value === "number" ? [value] : value.flatMap(flatten);
}
console.log(flatten([1, [2, [3, [4, 5]], 6]]));

// JavaScript engines do not optimize tail calls and the call stack
// is finite. A recursion that is too deep throws a `RangeError`.
function depth(n: number): number {
  return n === 0 ? 0 : 1 + depth(n - 1);
}
try {
  depth(1_000_000);
} catch (error) {
  console.log(error instanceof RangeError ? "stack overflow" : error);
}

// The fix is usually a loop.
function depthLoop(n: number): number {
  let total = 0;
  while (n-- > 0) total++;
  return total;
}
console.log(depthLoop(1_000_000));
```

```console
$ node recursion.ts
3628800
12586269025
root
  a
    a1
  b
nodes: 4
[ 1, 2, 3, 4, 5, 6 ]
stack overflow
1000000
```

---

[← Previous: Closures](15-closures.md) · [Contents](../README.md) · [Next: This →](17-this.md)
