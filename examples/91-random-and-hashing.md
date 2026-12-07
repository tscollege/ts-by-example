# Random Numbers and Hashing

`Math.random()` is fine for games and shuffling, but it is not secure and cannot be seeded. For anything that matters, such as tokens, passwords, and ids, use the `node:crypto` module. It also provides hashes, which turn any data into a fixed-size fingerprint, and message authentication codes.

```ts
import { createHash, createHmac, randomBytes, randomInt, randomUUID, scryptSync, timingSafeEqual } from "node:crypto";

// `Math.random()` returns a float in [0, 1). The output differs on
// every run, so we only print properties that always hold.
const roll = Math.floor(Math.random() * 6) + 1;
console.log(roll >= 1 && roll <= 6);

// `crypto.randomInt` gives an unbiased random integer in [min, max),
// from a secure source.
const secureRoll = randomInt(1, 7);
console.log(secureRoll >= 1 && secureRoll <= 6);

// Random identifiers. UUID version 4 has a fixed shape.
const id = randomUUID();
console.log(/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/.test(id));

// Random bytes, for tokens and keys. Encode as hex or base64url.
const token = randomBytes(16).toString("hex");
console.log(token.length, /^[0-9a-f]+$/.test(token));

// A seeded generator is repeatable, which is useful for tests and
// simulations. `Math.random` cannot be seeded, so write a small one.
// This is "mulberry32", a compact, good-enough, non-secure generator.
function createRandom(seed: number): () => number {
  let state = seed >>> 0;
  return () => {
    state = (state + 0x6d2b79f5) >>> 0;
    let t = state;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

const random = createRandom(42);
console.log([random(), random(), random()].map((n) => n.toFixed(4)));

const again = createRandom(42);
console.log(again().toFixed(4));

// Shuffle with Fisher-Yates, using a chosen random source.
function shuffle<T>(items: readonly T[], rand: () => number): T[] {
  const result = [...items];
  for (let i = result.length - 1; i > 0; i--) {
    const j = Math.floor(rand() * (i + 1));
    [result[i], result[j]] = [result[j] as T, result[i] as T];
  }
  return result;
}
console.log(shuffle([1, 2, 3, 4, 5, 6], createRandom(7)));

// Hashing. The same input always gives the same output, and a tiny
// change gives a completely different one.
const sha256 = (text: string) => createHash("sha256").update(text).digest("hex");
console.log(sha256("hello"));
console.log(sha256("hellp"));

// A keyed hash (HMAC) proves that a message came from someone who
// knows the secret, and was not altered.
const signature = createHmac("sha256", "secret-key").update("pay 100 to Ada").digest("hex");
console.log(signature);

// Compare secrets in constant time, so that timing does not leak
// how many leading characters matched.
const expected = Buffer.from(signature, "hex");
const received = Buffer.from(createHmac("sha256", "secret-key").update("pay 100 to Ada").digest("hex"), "hex");
console.log(expected.length === received.length && timingSafeEqual(expected, received));

// Passwords need a deliberately slow hash with a unique salt. A plain
// SHA-256 is far too fast. `scrypt` is built in. (Fixed salt here only
// to make the output repeatable. Use `randomBytes(16)` in real code.)
const hash = scryptSync("correct horse", "fixed-salt-for-demo", 16).toString("hex");
console.log(hash);
```

```console
$ node random-and-hashing.ts
true
true
true
32 true
[ '0.6011', '0.4483', '0.8525' ]
0.6011
[ 5, 2, 3, 4, 6, 1 ]
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
fdd7585e08c4e2afd71dcabdb4636c89d557a3f42db9e2040c8bbd1708aa4ce7
601771f9cd43b65b3c1025e6a0f9588863693058185fbce4f15e44b12d9b5c73
true
dca878f9ba753e999d1947f3a3c827e9
```

Rules of thumb: use `crypto` for anything security related, never invent your own hashing, use a slow password hash (`scrypt`, or a library implementing `argon2`) for passwords, and a fast one (`sha256`) for checksums and fingerprints.

---

[← Previous: Testing](90-testing.md) · [Contents](../README.md) · [Next: Encoding →](92-encoding.md)
