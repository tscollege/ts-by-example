# Resource Management

Files, connections, and locks must be released, and `try/finally` is easy to forget. The `using` declaration ties a resource's cleanup to a block: when the scope ends, normally or by an exception, the resource is disposed automatically. An object opts in by defining a `[Symbol.dispose]()` method.

```ts
// A disposable resource has a `[Symbol.dispose]` method. The
// `Disposable` interface describes it.
class Connection implements Disposable {
  name: string;

  constructor(name: string) {
    this.name = name;
    console.log(`open ${name}`);
  }

  query(sql: string): string {
    return `${this.name}: ${sql}`;
  }

  [Symbol.dispose](): void {
    console.log(`close ${this.name}`);
  }
}

// `using` disposes the value when the block exits.
{
  using db = new Connection("db");
  console.log(db.query("SELECT 1"));
}
console.log("after the block");

// Disposal also happens when an error is thrown.
try {
  using db = new Connection("flaky");
  throw new Error("query failed");
} catch (error) {
  console.log("caught:", error instanceof Error ? error.message : error);
}

// Several resources are disposed in reverse order of creation, like
// a stack, so later resources can depend on earlier ones.
function work(): void {
  using first = new Connection("first");
  using second = new Connection("second");
  console.log("working with", first.name, second.name);
}
work();

// Any object works if it has the method, such as a quick lock.
function lock(name: string): Disposable {
  console.log(`lock ${name}`);
  return { [Symbol.dispose]: () => console.log(`unlock ${name}`) };
}
function critical(): string {
  using _guard = lock("table");
  return "result computed under lock";
}
console.log(critical());

// For asynchronous cleanup, use `await using` with
// `[Symbol.asyncDispose]`.
class AsyncResource implements AsyncDisposable {
  async [Symbol.asyncDispose](): Promise<void> {
    await new Promise((resolve) => setTimeout(resolve, 10));
    console.log("async cleanup done");
  }
}

async function main(): Promise<void> {
  await using _resource = new AsyncResource();
  console.log("using async resource");
}
await main();

// `DisposableStack` collects cleanups to run together, even for
// things that are not disposable objects themselves.
{
  using stack = new DisposableStack();
  stack.defer(() => console.log("deferred 1"));
  stack.defer(() => console.log("deferred 2"));
  stack.use(new Connection("pooled"));
  console.log("stack in use");
}

// `using` accepts `null` and `undefined`, which are skipped, so
// optional resources work without a check.
{
  using maybe: Disposable | undefined = undefined;
  console.log("nothing to dispose", maybe);
}

// A value without the method is rejected at compile time (and would
// throw a `TypeError` at runtime).
function rejected(): void {
  // @ts-expect-error Property '[Symbol.dispose]' is missing in type '{ name: string; }' but required in type 'Disposable'.
  using nope = { name: "plain" };
}
void rejected;
```

```console
$ node resource-management.ts
open db
db: SELECT 1
close db
after the block
open flaky
close flaky
caught: query failed
open first
open second
working with first second
close second
close first
lock table
unlock table
result computed under lock
using async resource
async cleanup done
open pooled
stack in use
close pooled
deferred 2
deferred 1
nothing to dispose undefined
```

---

[← Previous: Result Types](67-result-types.md) · [Contents](../README.md) · [Next: Promises →](69-promises.md)
