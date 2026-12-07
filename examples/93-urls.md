# URLs

The `URL` class parses a URL into its parts and builds new ones, so you never need to take them apart with string tricks or regular expressions. It is a global in Node and in browsers. `URLSearchParams` handles the query string, with correct escaping.

```ts
// Parse a URL into parts.
const url = new URL("https://user:pass@example.com:8080/a/b/c.html?q=type+script&page=2#section");

console.log(url.protocol);
console.log(url.username, url.password);
console.log(url.hostname, url.port, url.host);
console.log(url.pathname);
console.log(url.search);
console.log(url.hash);
console.log(url.origin);

// A URL that cannot be parsed throws a `TypeError`. `URL.canParse`
// checks without throwing, and `URL.parse` returns `null` instead.
try {
  new URL("not a url");
} catch (error) {
  console.log(error instanceof TypeError ? "invalid URL" : error);
}
console.log(URL.canParse("https://example.com"), URL.canParse("example.com"));
console.log(URL.parse("nope"));

// A second argument is a base for relative URLs.
const docs = new URL("../guide/intro.html", "https://example.com/docs/api/index.html");
console.log(docs.href);

// The query string is available as `URLSearchParams`.
const params = url.searchParams;
console.log(params.get("q"), params.get("missing"), params.has("page"));

// `get` returns `string | null`, so handle the missing case.
const page = Number(params.get("page") ?? "1");
console.log(page + 1);

// Setting parameters escapes the values for you.
params.set("q", "a&b=c d");
params.append("tag", "x");
params.append("tag", "y");
console.log(url.search);
console.log(params.getAll("tag"));

// Iterate the pairs.
for (const [key, value] of params) {
  console.log(key, "=", value);
}

// Build a URL from scratch, a safe way to assemble a request.
const api = new URL("https://api.example.com/search");
api.pathname = "/v2/users";
api.searchParams.set("name", "Ada Lovelace");
api.searchParams.set("limit", "10");
api.hash = "results";
console.log(api.href);

// `URLSearchParams` also works alone, from a string, an object or
// pairs, and turns back into text with `toString`.
const form = new URLSearchParams({ user: "ada", note: "50% off & more" });
console.log(form.toString());
console.log(Object.fromEntries(new URLSearchParams("a=1&b=2&a=3")));

// Non-ASCII hosts and paths are encoded.
console.log(new URL("https://example.com/café menu").pathname);
console.log(new URL("https://münchen.example").hostname);

// Compare origins to decide whether two URLs are the same site.
const sameOrigin = (a: string, b: string) => new URL(a).origin === new URL(b).origin;
console.log(sameOrigin("https://example.com/a", "https://example.com/b?x=1"));
console.log(sameOrigin("https://example.com", "http://example.com"));

// Never concatenate user input into a URL by hand. Passing it as
// a parameter keeps it from changing the meaning of the URL.
const evil = "x&admin=true";
console.log(`https://example.com/?q=${evil}`);
const safe = new URL("https://example.com/");
safe.searchParams.set("q", evil);
console.log(safe.href);
```

```console
$ node urls.ts
https:
user pass
example.com 8080 example.com:8080
/a/b/c.html
?q=type+script&page=2
#section
https://example.com:8080
invalid URL
true false
null
https://example.com/docs/guide/intro.html
type script null true
3
?q=a%26b%3Dc+d&page=2&tag=x&tag=y
[ 'x', 'y' ]
q = a&b=c d
page = 2
tag = x
tag = y
https://api.example.com/v2/users?name=Ada+Lovelace&limit=10#results
user=ada&note=50%25+off+%26+more
{ a: '3', b: '2' }
/caf%C3%A9%20menu
xn--mnchen-3ya.example
true
false
https://example.com/?q=x&admin=true
https://example.com/?q=x%26admin%3Dtrue
```

---

[← Previous: Encoding](92-encoding.md) · [Contents](../README.md)
