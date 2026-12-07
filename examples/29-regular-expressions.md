# Regular Expressions

Regular expressions describe text patterns. Write one as a literal between slashes, or build it from a string with `new RegExp`. TypeScript types the results of matching, including the possibility that nothing matched.

```ts
// `test` answers yes or no.
const isYear = /^\d{4}$/;
console.log(isYear.test("2026"), isYear.test("26"));

// `match` without the `g` flag returns details about the first
// match, or `null`. The result type is `RegExpMatchArray | null`.
const date = "Released on 2026-12-25.".match(/(\d{4})-(\d{2})-(\d{2})/);
if (date) {
  const [whole, year, month, day] = date;
  console.log(whole, year, month, day, date.index);
}

// Named groups appear on `groups`. They may be missing in the type,
// so use `?.`.
const named = /(?<year>\d{4})-(?<month>\d{2})/.exec("on 2026-12");
console.log(named?.groups?.year, named?.groups?.month);

// With `g`, `match` returns every match as strings, and `matchAll`
// returns full match objects.
const text = "cat bat rat";
console.log(text.match(/\w+at/g));
for (const m of text.matchAll(/(?<first>\w)at/g)) {
  console.log(m.index, m.groups?.first);
}

// `replace` and `replaceAll` take a string or a function. In a string,
// `$1` refers to group one, and `$<name>` to a named group.
console.log("2026-12-25".replace(/(\d+)-(\d+)-(\d+)/, "$3/$2/$1"));
console.log("hello world".replace(/\b\w/g, (letter) => letter.toUpperCase()));

// Split on a pattern.
console.log("a1b22c333d".split(/\d+/));

// Flags: `i` ignore case, `m` multiline anchors, `s` dot matches
// newline, `u` Unicode mode, `y` sticky, `d` match indices.
console.log(/typescript/i.test("TypeScript"));
console.log("one\ntwo".match(/^t\w+$/m)?.[0]);
console.log(/a.b/s.test("a\nb"));

// In Unicode mode, `\p{...}` matches by character property.
console.log("héllo wörld".match(/\p{L}+/gu));
console.log(/^\p{Emoji_Presentation}$/u.test("😀"));

// Lookahead and lookbehind assert without consuming.
console.log("price: $42, cost: $7".match(/(?<=\$)\d+/g));

// A `g` regular expression remembers where it stopped (`lastIndex`),
// so reusing one with `test` can give surprising results.
const sticky = /a/g;
console.log(sticky.test("aa"), sticky.lastIndex, sticky.test("aa"), sticky.test("aa"));

// To put user input into a pattern, escape it first.
const userInput = "1+1=2 (really?)";
const literal = new RegExp(RegExp.escape(userInput));
console.log(literal.test("is 1+1=2 (really?) true"));
```

```console
$ node regular-expressions.ts
true false
2026-12-25 2026 12 25 12
2026 12
[ 'cat', 'bat', 'rat' ]
0 c
4 b
8 r
25/12/2026
Hello World
[ 'a', 'b', 'c', 'd' ]
true
two
true
[ 'héllo', 'wörld' ]
true
[ '42', '7' ]
true 1 true false
true
```

---

[← Previous: String Formatting](28-string-formatting.md) · [Contents](../README.md) · [Next: JSON →](30-json.md)
