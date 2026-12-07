# Strings

Strings are immutable sequences of UTF-16 code units. Every string method returns a new string. The standard library has most of what you need for searching, slicing, and cleaning up text.

```ts
const language = "TypeScript";

// Length and character access. `at` also takes negative indexes.
console.log(language.length, language[0], language.at(-1));

// Extract pieces. `slice(start, end)` is the one to remember.
console.log(language.slice(0, 4), language.slice(4), language.slice(-6));

// Searching.
console.log(language.includes("Script"), language.startsWith("Type"), language.endsWith("pt"));
console.log(language.indexOf("S"), language.indexOf("z"));

// Changing case and trimming.
console.log(language.toUpperCase(), language.toLowerCase());
console.log(JSON.stringify("  padded\n".trim()));

// Replace the first match, or every match.
console.log("a-b-c".replace("-", "+"), "a-b-c".replaceAll("-", "+"));

// Split into an array and join back.
const parts = "red,green,blue".split(",");
console.log(parts, parts.join(" | "));

// Repeat and pad.
console.log("ab".repeat(3), "7".padStart(3, "0"), "7".padEnd(3, "."));

// Strings compare with `===` by content, and with `<` by UTF-16 code
// unit order, which is not alphabetical order for all languages. Use
// `localeCompare` for people-friendly sorting.
console.log("a" < "b", "B" < "a", "é".localeCompare("f"));

// Strings are immutable. The compiler rejects assignment to a
// character, and in strict mode (always on in modules) it throws at
// runtime too.
const word = "cat";
try {
  // @ts-expect-error Index signature in type 'String' only permits reading.
  word[0] = "b";
} catch (error) {
  console.log(error instanceof TypeError ? "strings are immutable" : error);
}
console.log(word);

// A `string` is not always one character per element. `length`
// counts UTF-16 code units, so an emoji can count as two.
const emoji = "😀";
console.log(emoji.length, [...emoji].length, emoji.codePointAt(0));

// Spread or `Array.from` split by code point. Characters that combine
// several code points, like flags and accented letters in decomposed
// form, need `Intl.Segmenter` to count as the reader sees them.
const decomposed = "e\u0301"; // "e" followed by a combining accent
console.log(decomposed.length, decomposed.normalize("NFC").length);

// Escape sequences, and `String.raw` which keeps backslashes as typed.
console.log("tab:\there", "quote: \"");
console.log(String.raw`C:\temp\new`);

// Convert from other types.
console.log(String(42), (255).toString(16), String(null), `${[1, 2]}`);
```

```console
$ node strings.ts
10 T t
Type Script Script
true true true
4 -1
TYPESCRIPT typescript
"padded"
a+b-c a+b+c
[ 'red', 'green', 'blue' ] red | green | blue
ababab 007 7..
true true -1
strings are immutable
cat
2 1 128512
2 1
tab:	here quote: "
C:\temp\new
42 ff null 1,2
```

---

[← Previous: Readonly](26-readonly.md) · [Contents](../README.md) · [Next: String Formatting →](28-string-formatting.md)
