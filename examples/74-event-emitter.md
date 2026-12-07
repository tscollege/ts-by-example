# Event Emitter

`EventEmitter` from `node:events` is Node's publish/subscribe primitive. Objects emit named events, and any number of listeners react. Since `@types/node` makes `EventEmitter` generic, you can describe the events and the arguments each one carries, and the compiler checks the listener and `emit` arguments for those events.

```ts
import { EventEmitter, once } from "node:events";

// Describe the events: each key is an event name and its value is the
// tuple of arguments that listeners receive.
type ChatEvents = {
  message: [from: string, text: string];
  join: [user: string];
  leave: [user: string];
};

const room = new EventEmitter<ChatEvents>();

// `on` registers a listener. Its parameters are typed from the map.
room.on("join", (user) => console.log(`${user} joined`));
room.on("message", (from, text) => console.log(`${from}: ${text}`));

// `emit` calls the listeners synchronously, in registration order.
room.emit("join", "Ada");
room.emit("message", "Ada", "hello");

// The compiler checks the arguments of each known event. (This call
// sits in a function that is never run, since it would print "42 joined".)
function misuse(): void {
  // @ts-expect-error Argument of type 'number' is not assignable to parameter of type 'string'.
  room.emit("join", 42);
}
void misuse;

// `once` runs a listener a single time.
room.once("leave", (user) => console.log(`${user} left (first time only)`));
room.emit("leave", "Ada");
room.emit("leave", "Grace");

// `emit` returns whether anybody was listening.
console.log(room.emit("join", "Linus"), room.emit("leave", "nobody"));

// Remove a listener with `off`, which needs the same function.
const logger = (text: string) => console.log("log:", text);
room.on("message", (_from, text) => logger(text));
console.log("listeners:", room.listenerCount("message"));
room.removeAllListeners("message");
console.log("listeners:", room.listenerCount("message"));

// `events.once` turns the next event into a promise, so you can `await` it.
const waiting = once(room, "join");
setTimeout(() => room.emit("join", "Margaret"), 10);
const [who] = await waiting;
console.log("awaited:", who);

// Extend `EventEmitter` to build an object that emits.
type DownloadEvents = { progress: [percent: number]; done: [bytes: number] };

class Download extends EventEmitter<DownloadEvents> {
  start(): void {
    for (const percent of [25, 50, 100]) {
      this.emit("progress", percent);
    }
    this.emit("done", 2048);
  }
}
const download = new Download();
download.on("progress", (percent) => console.log(`${percent}%`));
download.on("done", (bytes) => console.log(`${bytes} bytes`));
download.start();

// An `error` event with no listener throws, so always handle it on
// emitters that can fail.
const risky = new EventEmitter();
try {
  risky.emit("error", new Error("unhandled failure"));
} catch (error) {
  console.log("thrown:", error instanceof Error ? error.message : error);
}
risky.on("error", (error: Error) => console.log("handled:", error.message));
risky.emit("error", new Error("handled failure"));

// Listeners run synchronously, so a slow one delays `emit`. Async
// listeners are not awaited, and their rejections are not caught by
// `emit`. Handle errors inside them.
```

```console
$ node event-emitter.ts
Ada joined
Ada: hello
Ada left (first time only)
Linus joined
true false
listeners: 2
listeners: 0
Margaret joined
awaited: Margaret
25%
50%
100%
2048 bytes
thrown: unhandled failure
handled: handled failure
```

---

[← Previous: Abort and Timeouts](73-abort-and-timeouts.md) · [Contents](../README.md) · [Next: HTTP Server →](75-http-server.md)
