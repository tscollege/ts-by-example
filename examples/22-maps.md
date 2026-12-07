# Maps

A `Map<K, V>` is a key-value collection. Compared with a plain object, a `Map` accepts keys of any type, remembers insertion order, knows its own size, and has no inherited keys to trip over. Use it for dictionaries whose keys come from data.

```ts
// Create a map with explicit key and value types.
const stock = new Map<string, number>();

// `set` returns the map, so calls can be chained.
stock.set("apples", 10).set("pears", 4);

// `get` returns `V | undefined`, because the key might be absent.
console.log(stock.get("apples"), stock.get("kiwis"));

// `has`, `delete`, and `size`.
console.log(stock.has("pears"), stock.delete("pears"), stock.has("pears"));
console.log(stock.size);

// Initialize from an array of `[key, value]` pairs. The types are
// inferred from the pairs.
const capitals = new Map([
  ["France", "Paris"],
  ["Japan", "Tokyo"],
  ["Kenya", "Nairobi"],
]);

// Iteration follows insertion order.
for (const [country, capital] of capitals) {
  console.log(`${capital} is the capital of ${country}`);
}
console.log([...capitals.keys()], [...capitals.values()]);

// Handle a missing key before using the value.
const population = new Map<string, number>([["Paris", 2_100_000]]);
const people = population.get("Paris");
if (people !== undefined) {
  console.log(people.toLocaleString("en-US"));
}

// Keys can be objects, compared by identity, not by content.
const keyA = { id: 1 };
const keyB = { id: 1 };
const byObject = new Map<{ id: number }, string>([[keyA, "first"]]);
console.log(byObject.get(keyA), byObject.get(keyB));

// Count things. The `??` operator supplies the starting value.
const counts = new Map<string, number>();
for (const word of "the cat and the hat and the bat".split(" ")) {
  counts.set(word, (counts.get(word) ?? 0) + 1);
}
console.log(counts);

// Group items into arrays, keyed by a function of each item.
const lengths = Map.groupBy(["a", "bb", "cc", "d", "eee"], (word) => word.length);
console.log(lengths);

// Convert between maps and objects.
console.log(Object.fromEntries(capitals));
console.log(new Map(Object.entries({ x: 1, y: 2 })));

// `forEach` also works. Note that the callback gets the value first.
capitals.forEach((capital, country) => console.log(country, "->", capital));
```

```console
$ node maps.ts
10 undefined
true true false
1
Paris is the capital of France
Tokyo is the capital of Japan
Nairobi is the capital of Kenya
[ 'France', 'Japan', 'Kenya' ] [ 'Paris', 'Tokyo', 'Nairobi' ]
2,100,000
first undefined
Map(5) { 'the' => 3, 'cat' => 1, 'and' => 2, 'hat' => 1, 'bat' => 1 }
Map(3) { 1 => [ 'a', 'd' ], 2 => [ 'bb', 'cc' ], 3 => [ 'eee' ] }
{ France: 'Paris', Japan: 'Tokyo', Kenya: 'Nairobi' }
Map(2) { 'x' => 1, 'y' => 2 }
France -> Paris
Japan -> Tokyo
Kenya -> Nairobi
```

---

[← Previous: Index Signatures](21-index-signatures.md) · [Contents](../README.md) · [Next: Sets →](23-sets.md)
