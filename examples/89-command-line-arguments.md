# Command-Line Arguments

A program receives the words typed after its name in `process.argv`. The first two entries are the path to Node and the path to your script, so the real arguments start at index 2. For anything beyond a couple of positional values, `util.parseArgs` parses flags, options and positional arguments, and returns them with types.

```ts
import { parseArgs } from "node:util";

// Raw arguments: everything after the script name.
const raw = process.argv.slice(2);
console.log("raw:", raw);

// `parseArgs` takes a description of what is allowed. Flags are
// `boolean`, options that take a value are `string`. The result is
// typed from this description.
const { values, positionals } = parseArgs({
  args: raw,
  allowPositionals: true,
  options: {
    name: { type: "string", short: "n", default: "world" },
    times: { type: "string", short: "t", default: "1" },
    shout: { type: "boolean", short: "s", default: false },
    help: { type: "boolean", short: "h" },
  },
});

// `values.name` is a `string` (it has a default), and `values.help`
// is `boolean | undefined` (it has none).
if (values.help) {
  console.log("usage: greet [--name NAME] [--times N] [--shout] [words...]");
  process.exit(0);
}

const times = Number(values.times);
if (!Number.isInteger(times) || times < 1) {
  console.error(`--times must be a positive integer, got "${values.times}"`);
  process.exitCode = 2; // set the exit status, but let output flush first
} else {
  let message = `Hello, ${values.name}!`;
  if (positionals.length > 0) message += ` (${positionals.join(" ")})`;
  if (values.shout) message = message.toUpperCase();
  for (let i = 0; i < times; i++) console.log(message);
}
```

Run it with different arguments:

```console
$ node command-line-arguments.ts
raw: []
Hello, world!
```

```console
$ node command-line-arguments.ts --name Ada -t 2 extra words
raw: [ '--name', 'Ada', '-t', '2', 'extra', 'words' ]
Hello, Ada! (extra words)
Hello, Ada! (extra words)
```

```console
$ node command-line-arguments.ts -s --name=Grace
raw: [ '-s', '--name=Grace' ]
HELLO, GRACE!
```

```console
$ node command-line-arguments.ts --help
raw: [ '--help' ]
usage: greet [--name NAME] [--times N] [--shout] [words...]
```

An invalid value sets a non-zero exit status, which is how scripts and CI tell success from failure. Read the status with `$?`:

```console
$ node command-line-arguments.ts --times zero 2>&1; echo "exit status: $?"
raw: [ '--times', 'zero' ]
--times must be a positive integer, got "zero"
exit status: 2
```

Unknown flags throw by default, so typos are not silently ignored:

```console
$ node command-line-arguments.ts --nme Ada 2>&1 | grep -c TypeError
1
```

Exit conventions: `0` means success and anything else means failure. Prefer setting `process.exitCode` and letting the program finish, instead of calling `process.exit()`, which can cut off pending output and cleanup.

---

[← Previous: Environment Variables](88-environment-variables.md) · [Contents](../README.md) · [Next: Testing →](90-testing.md)
