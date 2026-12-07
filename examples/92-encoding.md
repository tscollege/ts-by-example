# Encoding

Text is made of characters, but files and networks carry bytes. Converting between them is encoding. JavaScript strings are UTF-16 in memory, almost everything outside uses UTF-8, and binary data that must travel as text is written in hex or base64. `Buffer` and `Uint8Array` hold the bytes, and `TextEncoder` and `TextDecoder` do the conversion.

```ts
// Text to bytes and back. `TextEncoder` always produces UTF-8.
const encoder = new TextEncoder();
const decoder = new TextDecoder();

const bytes: Uint8Array = encoder.encode("héllo 😀");
console.log(bytes);
console.log(bytes.length, "bytes for", [..."héllo 😀"].length, "characters");
console.log(decoder.decode(bytes));

// Different characters take a different number of bytes in UTF-8.
for (const char of ["a", "é", "€", "😀"]) {
  console.log(char, encoder.encode(char).length);
}

// `Buffer` is Node's byte container. It is a `Uint8Array` with extras
// for encoding. Convert strings with the encoding you name.
const buffer = Buffer.from("TypeScript", "utf8");
console.log(buffer.toString("hex"));
console.log(buffer.toString("base64"));
console.log(buffer.toString("base64url"));

// And back from hex or base64.
console.log(Buffer.from("54797065", "hex").toString("utf8"));
console.log(Buffer.from("VHlwZVNjcmlwdA==", "base64").toString("utf8"));

// Base64 grows data by about a third, and is for transport, not secrecy.
const data = Buffer.alloc(30, 0xff);
console.log(data.toString("base64").length);

// `base64url` replaces `+` and `/`, which makes it safe in URLs. It is
// what JSON Web Tokens use.
const raw = Buffer.from([0xfb, 0xff, 0xfe]);
console.log(raw.toString("base64"), raw.toString("base64url"));

// `btoa` and `atob` are the browser functions, available in Node too.
// They only accept Latin-1 text, so encode to bytes first for Unicode.
console.log(btoa("hello"), atob("aGVsbG8="));

// Length in bytes is not the same as `length` of the string.
console.log("😀".length, Buffer.byteLength("😀"));

// Invalid UTF-8 decodes to a replacement character, unless you ask
// the decoder to be strict.
const broken = new Uint8Array([0x68, 0x69, 0xff]);
console.log(new TextDecoder().decode(broken));
try {
  new TextDecoder("utf-8", { fatal: true }).decode(broken);
} catch (error) {
  console.log(error instanceof TypeError ? "invalid UTF-8" : error);
}

// Percent-encoding for URLs. `encodeURIComponent` escapes everything
// except letters, digits and `- _ . ! ~ * ' ( )`.
console.log(encodeURIComponent("a b&c=d/é"));
console.log(decodeURIComponent("a%20b%26c"));

// Work with binary layouts using `DataView`: write a number into
// bytes, choosing the byte order.
const view = new DataView(new ArrayBuffer(4));
view.setUint32(0, 0x12345678, false); // big-endian
console.log(Buffer.from(view.buffer).toString("hex"));
view.setUint32(0, 0x12345678, true); // little-endian
console.log(Buffer.from(view.buffer).toString("hex"));

// Typed arrays share the underlying memory.
const numbers = new Uint16Array([1, 256, 65535]);
console.log(numbers, new Uint8Array(numbers.buffer));

// Compare and concatenate bytes.
console.log(Buffer.concat([Buffer.from("ab"), Buffer.from("cd")]).toString());
console.log(Buffer.from("abc").equals(Buffer.from("abc")));
```

```console
$ node encoding.ts
Uint8Array(11) [
  104, 195, 169, 108,
  108, 111,  32, 240,
  159, 152, 128
]
11 bytes for 7 characters
héllo 😀
a 1
é 2
€ 3
😀 4
54797065536372697074
VHlwZVNjcmlwdA==
VHlwZVNjcmlwdA
Type
TypeScript
40
+//+ -__-
aGVsbG8= hello
2 4
hi�
invalid UTF-8
a%20b%26c%3Dd%2F%C3%A9
a b&c
12345678
78563412
Uint16Array(3) [ 1, 256, 65535 ] Uint8Array(6) [ 1, 0, 0, 1, 255, 255 ]
abcd
true
```

---

[← Previous: Random Numbers and Hashing](91-random-and-hashing.md) · [Contents](../README.md) · [Next: URLs →](93-urls.md)
