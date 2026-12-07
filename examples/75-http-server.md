# HTTP Server

Node ships an HTTP server in `node:http`. You give `createServer` a function that receives a request and a response, then `listen` on a port. The types from `@types/node` describe both objects. To keep this example self-contained, the program starts the server on a free port, calls it with `fetch`, and shuts it down.

```ts
import { createServer, type IncomingMessage, type ServerResponse } from "node:http";
import type { AddressInfo } from "node:net";

type User = { id: number; name: string };
const users: User[] = [
  { id: 1, name: "Ada" },
  { id: 2, name: "Grace" },
];

// Send a JSON response with a status code.
function sendJson(res: ServerResponse, status: number, body: unknown): void {
  res.writeHead(status, { "content-type": "application/json" });
  res.end(JSON.stringify(body));
}

// Collect the body of a request. A request is an async iterable of
// chunks, so `for await` reads it.
async function readBody(req: IncomingMessage): Promise<string> {
  const chunks: Buffer[] = [];
  for await (const chunk of req) {
    chunks.push(chunk as Buffer);
  }
  return Buffer.concat(chunks).toString("utf8");
}

// The request handler is the heart of the server: it looks at the
// method and the URL, and decides what to send back.
async function handle(req: IncomingMessage, res: ServerResponse): Promise<void> {
  const url = new URL(req.url ?? "/", "http://localhost");

  if (req.method === "GET" && url.pathname === "/hello") {
    res.writeHead(200, { "content-type": "text/plain" });
    res.end(`Hello, ${url.searchParams.get("name") ?? "world"}!`);
    return;
  }

  const match = /^\/users\/(\d+)$/.exec(url.pathname);
  if (req.method === "GET" && match) {
    const user = users.find((u) => u.id === Number(match[1]));
    return user ? sendJson(res, 200, user) : sendJson(res, 404, { error: "no such user" });
  }

  if (req.method === "POST" && url.pathname === "/users") {
    try {
      const data: unknown = JSON.parse(await readBody(req));
      if (typeof data !== "object" || data === null || !("name" in data) || typeof data.name !== "string") {
        return sendJson(res, 400, { error: "name is required" });
      }
      const user: User = { id: users.length + 1, name: data.name };
      users.push(user);
      return sendJson(res, 201, user);
    } catch {
      return sendJson(res, 400, { error: "invalid JSON" });
    }
  }

  sendJson(res, 404, { error: "not found" });
}

const server = createServer((req, res) => {
  // `handle` is async, so catch its failures. An unhandled rejection
  // would otherwise crash the process.
  handle(req, res).catch(() => {
    res.writeHead(500).end();
  });
});

// Port 0 asks the operating system for any free port.
await new Promise<void>((resolve) => server.listen(0, "127.0.0.1", resolve));
const { port } = server.address() as AddressInfo;
const base = `http://127.0.0.1:${port}`;
console.log("server is listening");

// Exercise the routes with `fetch`.
console.log(await (await fetch(`${base}/hello?name=TypeScript`)).text());

const found = await fetch(`${base}/users/2`);
console.log(found.status, await found.json());

const missing = await fetch(`${base}/users/99`);
console.log(missing.status, await missing.json());

const created = await fetch(`${base}/users`, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ name: "Linus" }),
});
console.log(created.status, await created.json());

const invalid = await fetch(`${base}/users`, { method: "POST", body: "{ nope" });
console.log(invalid.status, await invalid.json());

console.log((await fetch(`${base}/elsewhere`)).status);

// Shut down: stop accepting connections and drop idle keep-alive ones.
server.close();
server.closeAllConnections();
console.log("server closed");
```

```console
$ node http-server.ts
server is listening
Hello, TypeScript!
200 { id: 2, name: 'Grace' }
404 { error: 'no such user' }
201 { id: 3, name: 'Linus' }
400 { error: 'invalid JSON' }
404
server closed
```

---

[← Previous: Event Emitter](74-event-emitter.md) · [Contents](../README.md) · [Next: HTTP Client →](76-http-client.md)
