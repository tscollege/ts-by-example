# HTTP Client

`fetch` is built into Node and is the same API as in browsers. It returns a promise for a `Response`. Two details trip people up: `fetch` only rejects on network failures, not on HTTP error statuses like 404, and `response.json()` returns `unknown` data you should validate. The program below starts a small local server so the example runs offline.

```ts
import { createServer, type IncomingMessage, type ServerResponse } from "node:http";
import type { AddressInfo } from "node:net";

// A tiny server to talk to. It echoes details of each request back as JSON.
async function respond(req: IncomingMessage, res: ServerResponse): Promise<void> {
  const url = new URL(req.url ?? "/", "http://localhost");

  if (url.pathname === "/slow") {
    await new Promise((resolve) => setTimeout(resolve, 300));
  }
  if (url.pathname === "/missing") {
    res.writeHead(404, { "content-type": "application/json" });
    res.end(JSON.stringify({ error: "not found" }));
    return;
  }

  let body = "";
  for await (const chunk of req) body += chunk;

  res.writeHead(200, { "content-type": "application/json", "x-served-by": "example" });
  res.end(
    JSON.stringify({
      method: req.method,
      path: url.pathname,
      query: Object.fromEntries(url.searchParams),
      contentType: req.headers["content-type"] ?? null,
      body,
    }),
  );
}

// A client can disconnect mid-request, as the timeout example below
// does, which makes the handler fail. Catch that, or the unhandled
// rejection would crash the server process.
const server = createServer((req, res) => {
  respond(req, res).catch(() => res.destroy());
});
await new Promise<void>((resolve) => server.listen(0, "127.0.0.1", resolve));
const base = `http://127.0.0.1:${(server.address() as AddressInfo).port}`;

// A GET request. `response.json()` is typed `Promise<any>` in the
// DOM-style definitions, so assign it to `unknown` and check it.
const response = await fetch(`${base}/items`);
console.log(response.status, response.ok, response.headers.get("x-served-by"));
const data: unknown = await response.json();
console.log(data);

// Build query strings safely with `URLSearchParams`.
const params = new URLSearchParams({ q: "type script", page: "2" });
const searched = await fetch(`${base}/search?${params}`);
const result = (await searched.json()) as { query: Record<string, string> };
console.log(result.query);

// A POST with a JSON body.
const posted = await fetch(`${base}/items`, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ name: "widget" }),
});
const echoed = (await posted.json()) as { method: string; contentType: string; body: string };
console.log(echoed.method, echoed.contentType, echoed.body);

// `fetch` does not reject for 404 or 500. Check `response.ok`.
const notFound = await fetch(`${base}/missing`);
console.log(notFound.status, notFound.ok);

// A helper that turns HTTP errors into exceptions and validates the shape.
class HttpError extends Error {
  readonly status: number;
  constructor(status: number, message: string) {
    super(message);
    this.name = "HttpError";
    this.status = status;
  }
}

async function getJson<T>(url: string, isValid: (value: unknown) => value is T): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) throw new HttpError(res.status, `${res.status} for ${new URL(url).pathname}`);
  const value: unknown = await res.json();
  if (!isValid(value)) throw new TypeError("unexpected response shape");
  return value;
}

const hasPath = (value: unknown): value is { path: string } =>
  typeof value === "object" && value !== null && "path" in value && typeof value.path === "string";

console.log((await getJson(`${base}/ok`, hasPath)).path);
try {
  await getJson(`${base}/missing`, hasPath);
} catch (error) {
  console.log(error instanceof HttpError ? `HttpError ${error.status}` : error);
}

// Read other body formats: `text()`, `arrayBuffer()`, `blob()`.
console.log((await (await fetch(`${base}/text`)).text()).length > 0);

// Time out slow requests with an `AbortSignal`.
try {
  await fetch(`${base}/slow`, { signal: AbortSignal.timeout(50) });
} catch (error) {
  console.log(error instanceof Error ? error.name : error);
}

// Several requests at once.
const urls = ["a", "b", "c"].map((name) => `${base}/${name}`);
const paths = await Promise.all(urls.map(async (u) => ((await (await fetch(u)).json()) as { path: string }).path));
console.log(paths);

server.close();
server.closeAllConnections();
```

```console
$ node http-client.ts
200 true example
{
  method: 'GET',
  path: '/items',
  query: {},
  contentType: null,
  body: ''
}
{ q: 'type script', page: '2' }
POST application/json {"name":"widget"}
404 false
/ok
HttpError 404
true
TimeoutError
[ '/a', '/b', '/c' ]
```

---

[← Previous: HTTP Server](75-http-server.md) · [Contents](../README.md) · [Next: Modules →](77-modules.md)
