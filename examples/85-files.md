# Files

`node:fs/promises` reads and writes files with promises, so it fits naturally with `async`/`await`. File operations can fail in many ways, such as a missing file or no permission, and TypeScript types the failure as `unknown`, so you narrow it to check the error code.

```ts
import { appendFile, mkdtemp, readFile, rename, rm, stat, writeFile, copyFile, open } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";

// Work in a fresh temporary directory, and delete it at the end.
const dir = await mkdtemp(join(tmpdir(), "ts-by-example-"));

try {
  const file = join(dir, "notes.txt");

  // Write replaces the content. Strings are UTF-8 by default.
  await writeFile(file, "first line\n");

  // Append adds to the end.
  await appendFile(file, "second line\n");

  // Read as text when you give an encoding. Without one you get a `Buffer`.
  const text = await readFile(file, "utf8");
  console.log(JSON.stringify(text));
  const bytes = await readFile(file);
  console.log(bytes.length, bytes[0]);

  // Information about a file.
  const info = await stat(file);
  console.log(info.size, info.isFile(), info.isDirectory());

  // JSON round trip, the usual way to store small data.
  const config = { name: "demo", retries: 3 };
  const jsonFile = join(dir, "config.json");
  await writeFile(jsonFile, JSON.stringify(config, null, 2));
  const loaded: unknown = JSON.parse(await readFile(jsonFile, "utf8"));
  console.log(loaded);

  // Copy, rename and remove.
  await copyFile(file, join(dir, "copy.txt"));
  await rename(join(dir, "copy.txt"), join(dir, "moved.txt"));
  console.log((await readFile(join(dir, "moved.txt"), "utf8")).split("\n").length - 1, "lines");
  await rm(join(dir, "moved.txt"));

  // A missing file rejects with an error that has a `code`. The error
  // is `unknown`, so check its shape before reading `code`.
  try {
    await readFile(join(dir, "missing.txt"), "utf8");
  } catch (error) {
    const code = (error as NodeJS.ErrnoException).code;
    console.log(code === "ENOENT" ? "no such file" : error);
  }

  // Check existence by trying, not by asking first. A check followed
  // by an action can go wrong if the file changes in between.
  async function readIfExists(path: string): Promise<string | undefined> {
    try {
      return await readFile(path, "utf8");
    } catch (error) {
      if ((error as NodeJS.ErrnoException).code === "ENOENT") return undefined;
      throw error;
    }
  }
  console.log(await readIfExists(join(dir, "nope")), (await readIfExists(file))?.length);

  // Open a file handle to read line by line, without loading it all.
  // The handle is closed automatically by `await using`.
  await using handle = await open(file);
  for await (const line of handle.readLines()) {
    console.log("line:", line);
  }

  // Create-only writes: the "wx" flag fails if the file already exists.
  try {
    await writeFile(file, "overwrite?", { flag: "wx" });
  } catch (error) {
    console.log((error as NodeJS.ErrnoException).code);
  }
} finally {
  // Always clean up, even if something above failed.
  await rm(dir, { recursive: true, force: true });
}
```

```console
$ node files.ts
"first line\nsecond line\n"
23 102
23 true false
{ name: 'demo', retries: 3 }
2 lines
no such file
undefined 23
line: first line
line: second line
EEXIST
```

For huge files, read in a stream (`createReadStream`) instead of loading everything with `readFile`. The synchronous variants (`readFileSync` and friends) are fine in short scripts and startup code, but block the event loop in a server.

---

[← Previous: TypeScript 7](84-typescript-7.md) · [Contents](../README.md) · [Next: Directories →](86-directories.md)
