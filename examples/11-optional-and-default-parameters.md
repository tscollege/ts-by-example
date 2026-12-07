# Optional and Default Parameters

In JavaScript any argument can be left out. TypeScript is stricter: a parameter is required unless you mark it optional with `?` or give it a default value. Both make the parameter's type include `undefined` inside the function.

```ts
// `greeting?` is optional. Inside the function its type is
// `string | undefined`.
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Hello"}, ${name}!`;
}
console.log(greet("Ada"));
console.log(greet("Ada", "Welcome"));

// A default value makes a parameter optional for the caller, and the
// type inside the function is plain `number` or `string`.
function pad(text: string, width = 6, fill = "."): string {
  return text.padStart(width, fill);
}
console.log(pad("ts"));
console.log(pad("ts", 4));

// Passing `undefined` explicitly triggers the default, which lets you
// skip over earlier parameters.
console.log(pad("ts", undefined, "-"));

// A default can use earlier parameters.
function area(width: number, height = width): number {
  return width * height;
}
console.log(area(3), area(3, 4));

// Optional parameters must come after required ones. This is an error:
//
//   function bad(a?: number, b: number) {}
//   error TS1016: A required parameter cannot follow an optional parameter.

// When a function has many optional settings, take one options
// object and destructure it with defaults. Callers can name what
// they set and skip the rest.
interface ConnectOptions {
  host?: string;
  port?: number;
  secure?: boolean;
}

function connect({ host = "localhost", port = 80, secure = false }: ConnectOptions = {}): string {
  return `${secure ? "https" : "http"}://${host}:${port}`;
}

console.log(connect());
console.log(connect({ port: 8080 }));
console.log(connect({ host: "example.com", secure: true, port: 443 }));
```

```console
$ node optional-and-default-parameters.ts
Hello, Ada!
Welcome, Ada!
....ts
..ts
----ts
9 12
http://localhost:80
http://localhost:8080
https://example.com:443
```

---

[← Previous: Functions](10-functions.md) · [Contents](../README.md) · [Next: Rest Parameters →](12-rest-parameters.md)
