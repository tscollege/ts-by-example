# Async/Await

`async` and `await` let you write asynchronous code that reads like synchronous code. An `async` function always returns a promise. Inside it, `await` pauses the function until a promise settles, then gives you the result or throws the rejection, so ordinary `try/catch` works.

```ts
const sleep = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

// An `async` function returns `Promise<T>` for whatever it returns.
async function fetchUser(id: number): Promise<{ id: number; name: string }> {
  await sleep(10); // pause without blocking other work
  if (id < 0) throw new Error(`bad id ${id}`);
  return { id, name: `user${id}` };
}

// `await` unwraps the promise.
const user = await fetchUser(1);
console.log(user.name);

// Rejections become exceptions at the `await`.
try {
  await fetchUser(-1);
} catch (error) {
  console.log("failed:", error instanceof Error ? error.message : error);
}

// Sequential awaits run one after another. This takes about 30 ms.
async function sequential(): Promise<number[]> {
  const a = await fetchUser(1);
  const b = await fetchUser(2);
  const c = await fetchUser(3);
  return [a.id, b.id, c.id];
}

// Start the operations first, then await them together, to run them
// concurrently. This takes about 10 ms. `Promise.all` is covered in
// the next example.
async function concurrent(): Promise<number[]> {
  const users = await Promise.all([fetchUser(1), fetchUser(2), fetchUser(3)]);
  return users.map((u) => u.id);
}

let start = performance.now();
console.log(await sequential());
const sequentialMs = performance.now() - start;

start = performance.now();
console.log(await concurrent());
const concurrentMs = performance.now() - start;
console.log("concurrent is faster:", concurrentMs < sequentialMs);

// `await` in a loop processes items in order.
for (const id of [1, 2, 3]) {
  const { name } = await fetchUser(id);
  console.log(name);
}

// But `forEach` does not wait for async callbacks. Use `for...of`,
// or `Promise.all` with `map` for parallel work.
const names = await Promise.all([4, 5].map(async (id) => (await fetchUser(id)).name));
console.log(names);

// Arrow functions and methods can be async too.
const double = async (n: number) => n * 2;
console.log(await double(21));

class Api {
  async load(id: number): Promise<string> {
    return (await fetchUser(id)).name;
  }
}
console.log(await new Api().load(9));

// Awaiting a non-promise just gives the value back.
console.log(await 42);

// An `async` function never throws synchronously. It returns a
// rejected promise instead.
const promise = fetchUser(-5);
console.log(promise instanceof Promise);
promise.catch(() => console.log("rejection handled"));

// The result type of `await` is `Awaited<T>`, which also flattens
// nested promises. The type of `fetchUser(1)` is `Promise<...>`, and
// `await` gives the inner type.
type Loaded = Awaited<ReturnType<typeof fetchUser>>;
const loaded: Loaded = user;
console.log(loaded.id);
```

```console
$ node async-await.ts
user1
failed: bad id -1
[ 1, 2, 3 ]
[ 1, 2, 3 ]
concurrent is faster: true
user1
user2
user3
[ 'user4', 'user5' ]
42
user9
42
true
1
rejection handled
```

---

[← Previous: Promises](69-promises.md) · [Contents](../README.md) · [Next: Promise Combinators →](71-promise-combinators.md)
