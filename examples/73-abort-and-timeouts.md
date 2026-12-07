# Abort and Timeouts

Promises cannot be cancelled by themselves, so JavaScript uses a separate object to say "stop": the `AbortController`. You hand its `signal` to cancellable work, and call `abort()` when you change your mind. Timeouts are the same mechanism with a timer attached.

```ts
import { setTimeout as sleep } from "node:timers/promises";

// Work that can be cancelled accepts a signal and stops when it fires.
async function slowTask(name: string, ms: number, signal: AbortSignal): Promise<string> {
  // `sleep` from `node:timers/promises` rejects when the signal aborts.
  await sleep(ms, undefined, { signal });
  return `${name} finished`;
}

// Cancel from the outside with an `AbortController`.
const controller = new AbortController();
const running = slowTask("download", 1000, controller.signal);
setTimeout(() => controller.abort(), 10);

try {
  await running;
} catch (error) {
  // The rejection reason is an `AbortError`.
  console.log(error instanceof Error ? error.name : error);
}
console.log("aborted:", controller.signal.aborted);

// `abort(reason)` supplies your own reason, stored on the signal.
const custom = new AbortController();
custom.abort(new Error("user pressed cancel"));
console.log(custom.signal.reason instanceof Error ? custom.signal.reason.message : custom.signal.reason);

// `AbortSignal.timeout(ms)` makes a signal that aborts by itself.
// The timer promise rejects with an `AbortError`, and the `cause`
// records that the reason was a timeout.
try {
  await slowTask("upload", 1000, AbortSignal.timeout(20));
} catch (error) {
  if (error instanceof Error) {
    const cause = error.cause instanceof Error ? error.cause.name : "none";
    console.log(error.name, "caused by", cause);
  }
}

// Listen for the abort to clean up.
const listening = new AbortController();
listening.signal.addEventListener("abort", () => console.log("abort event fired"), { once: true });
listening.abort();

// Check cooperatively in your own loops. `throwIfAborted` throws the
// signal's reason when it has been aborted.
async function processAll(items: number[], signal: AbortSignal): Promise<number> {
  let done = 0;
  for (const _item of items) {
    signal.throwIfAborted();
    await sleep(5);
    done++;
  }
  return done;
}
const batch = new AbortController();
setTimeout(() => batch.abort(new Error("stopped early")), 18);
try {
  await processAll([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], batch.signal);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}

// Combine signals: abort on either a timeout or a manual cancel.
const manual = new AbortController();
const either = AbortSignal.any([manual.signal, AbortSignal.timeout(1000)]);
manual.abort();
console.log("combined aborted:", either.aborted);

// A timeout for a promise that does not support signals: race it, and
// remember that the underlying work still runs to completion.
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  const timeout = sleep(ms).then(() => {
    throw new Error(`timed out after ${ms} ms`);
  });
  return Promise.race([promise, timeout]);
}
try {
  await withTimeout(sleep(200, "late"), 10);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}
console.log(await withTimeout(sleep(5, "on time"), 200));
```

```console
$ node abort-and-timeouts.ts
AbortError
aborted: true
user pressed cancel
AbortError caused by TimeoutError
abort event fired
stopped early
combined aborted: true
timed out after 10 ms
on time
```

Many standard APIs accept a `signal` option, including `fetch`, `fs.promises` methods, `events.once`, and timers, so the same controller can cancel several operations at once.

---

[← Previous: Async Iterators](72-async-iterators.md) · [Contents](../README.md) · [Next: Event Emitter →](74-event-emitter.md)
