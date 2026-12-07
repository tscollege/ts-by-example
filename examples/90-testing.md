# Testing

Node has a test runner built in, so a project can have tests without installing anything. `node:test` provides `test`, `describe`, `it` and hooks, and `node:assert` provides the assertions. Because Node runs TypeScript directly, tests are plain `.ts` files and `node --test` finds and runs them.

First, the code under test:

```ts
// file: calculator.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function divide(a: number, b: number): number {
  if (b === 0) throw new RangeError("division by zero");
  return a / b;
}

export async function fetchRate(currency: string, load: (c: string) => Promise<number>): Promise<number> {
  const rate = await load(currency);
  if (rate <= 0) throw new Error(`invalid rate for ${currency}`);
  return rate;
}
```

Then its tests. By convention they live in a file ending in `.test.ts`:

```ts
// file: calculator.test.ts
import assert from "node:assert/strict";
import { afterEach, beforeEach, describe, it, mock, test } from "node:test";
import { add, divide, fetchRate } from "./calculator.ts";

// A top-level `test` is the simplest form.
test("adds two numbers", () => {
  assert.equal(add(1, 2), 3);
});

// `describe` groups related tests, and `it` is an alias of `test`.
describe("divide", () => {
  it("divides", () => {
    assert.equal(divide(6, 3), 2);
  });

  it("throws on zero", () => {
    // `throws` checks that the function throws, and the second
    // argument checks which error it is.
    assert.throws(() => divide(1, 0), RangeError);
    assert.throws(() => divide(1, 0), { message: "division by zero" });
  });
});

// Async tests return a promise. Use `rejects` for failing promises.
describe("fetchRate", () => {
  it("returns the rate", async () => {
    assert.equal(await fetchRate("EUR", async () => 0.9), 0.9);
  });

  it("rejects an invalid rate", async () => {
    await assert.rejects(fetchRate("XXX", async () => 0), /invalid rate for XXX/);
  });
});

// `deepEqual` compares objects and arrays by content. With the
// `strict` assert module, `equal` uses `===` and `deepEqual` is strict.
test("compares structures", () => {
  assert.deepEqual({ items: [1, 2], ok: true }, { items: [1, 2], ok: true });
  assert.notDeepEqual([1, 2], [2, 1]);
});

// Hooks run around each test in the surrounding `describe`.
describe("with setup", () => {
  let log: string[];

  beforeEach(() => {
    log = ["ready"];
  });
  afterEach(() => {
    log.length = 0;
  });

  it("starts fresh", () => {
    log.push("used");
    assert.deepEqual(log, ["ready", "used"]);
  });
  it("starts fresh again", () => {
    assert.deepEqual(log, ["ready"]);
  });
});

// Mocks replace a function and record how it was called.
test("calls the loader once", async () => {
  const load = mock.fn(async (_currency: string) => 1.5);
  await fetchRate("GBP", load);
  assert.equal(load.mock.callCount(), 1);
  assert.deepEqual(load.mock.calls[0]?.arguments, ["GBP"]);
});

// Subtests, generated tests, and tests that are skipped or planned.
test("table of cases", async (t) => {
  const cases: [number, number, number][] = [
    [1, 1, 2],
    [2, 3, 5],
    [-1, 1, 0],
  ];
  for (const [a, b, expected] of cases) {
    await t.test(`${a} + ${b} = ${expected}`, () => {
      assert.equal(add(a, b), expected);
    });
  }
});

test("not ready yet", { skip: "waiting for the API" }, () => {});
test.todo("support complex numbers");
```

Run the tests with `node --test`. Without arguments it runs every `*.test.ts`, `*.test.js` and similar file it finds. The default report includes timings, which change on every run, so here they are filtered out and only the results are kept:

```console
$ node --test --test-reporter=spec calculator.test.ts | sed -E 's/ \([0-9.]+ms\)//' | grep -E "✔|✖|﹣|▶|ℹ (tests|pass|fail|skipped|todo)"
✔ adds two numbers
▶ divide
  ✔ divides
  ✔ throws on zero
✔ divide
▶ fetchRate
  ✔ returns the rate
  ✔ rejects an invalid rate
✔ fetchRate
✔ compares structures
▶ with setup
  ✔ starts fresh
  ✔ starts fresh again
✔ with setup
✔ calls the loader once
▶ table of cases
  ✔ 1 + 1 = 2
  ✔ 2 + 3 = 5
  ✔ -1 + 1 = 0
✔ table of cases
﹣ not ready yet # waiting for the API
✔ support complex numbers # TODO
ℹ tests 15
ℹ pass 13
ℹ fail 0
ℹ skipped 1
ℹ todo 1
```

A failing assertion prints both values side by side and the process exits with a non-zero status, so the same command works in CI. Useful options are `--watch` to rerun on change, `--test-name-pattern="divide"` to run a subset, and `--experimental-test-coverage` for a coverage report.

---

[← Previous: Command-Line Arguments](89-command-line-arguments.md) · [Contents](../README.md) · [Next: Random Numbers and Hashing →](91-random-and-hashing.md)
