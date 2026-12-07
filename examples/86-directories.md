# Directories

Directories are created, listed, walked and removed with the same `node:fs/promises` module. Listing returns names, or richer `Dirent` objects that tell you whether each entry is a file or a folder, and `glob` finds files by pattern.

```ts
import { glob, mkdir, mkdtemp, readdir, rm, stat, writeFile } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join, relative } from "node:path";

const root = await mkdtemp(join(tmpdir(), "ts-by-example-"));

try {
  // `recursive: true` creates every missing parent, and does not fail
  // if the directory is already there.
  await mkdir(join(root, "src", "utils"), { recursive: true });
  await mkdir(join(root, "docs"));

  await writeFile(join(root, "README.md"), "# demo");
  await writeFile(join(root, "src", "index.ts"), "export {};");
  await writeFile(join(root, "src", "utils", "math.ts"), "export {};");
  await writeFile(join(root, "src", "utils", "math.test.ts"), "export {};");
  await writeFile(join(root, "docs", "guide.md"), "# guide");

  // List one directory. Sort, because the order is not guaranteed.
  const names = await readdir(root);
  console.log(names.toSorted());

  // `withFileTypes` returns `Dirent` objects, so you know what each
  // entry is without another `stat` call per entry.
  const entries = await readdir(root, { withFileTypes: true });
  for (const entry of entries.toSorted((a, b) => a.name.localeCompare(b.name))) {
    console.log(entry.isDirectory() ? "dir " : "file", entry.name);
  }

  // `recursive: true` walks the whole tree. Paths are relative to `root`.
  const all = await readdir(root, { recursive: true });
  console.log(all.toSorted());

  // Match files with a glob pattern. The result is an async iterator
  // of paths, which `Array.fromAsync` collects.
  const sources = await Array.fromAsync(glob("**/*.ts", { cwd: root }));
  console.log(sources.toSorted());

  const tests = await Array.fromAsync(glob("src/**/*.test.ts", { cwd: root }));
  console.log(tests);

  // Walk a tree yourself when you need to treat folders specially,
  // for example to skip some of them. This recursive generator
  // yields every file path.
  async function* walk(dir: string): AsyncGenerator<string> {
    for (const entry of await readdir(dir, { withFileTypes: true })) {
      const path = join(dir, entry.name);
      if (entry.isDirectory()) {
        yield* walk(path);
      } else {
        yield path;
      }
    }
  }

  const sizes: [string, number][] = [];
  for await (const path of walk(root)) {
    sizes.push([relative(root, path), (await stat(path)).size]);
  }
  console.log(sizes.toSorted(([a], [b]) => a.localeCompare(b)));

  // Remove a directory only when you mean it: `rm` with `recursive`
  // deletes everything under it.
  await rm(join(root, "docs"), { recursive: true });
  console.log((await readdir(root)).toSorted());

  // Listing a folder that does not exist rejects with ENOENT.
  try {
    await readdir(join(root, "docs"));
  } catch (error) {
    console.log((error as NodeJS.ErrnoException).code);
  }
} finally {
  await rm(root, { recursive: true, force: true });
}
```

```console
$ node directories.ts
[ 'README.md', 'docs', 'src' ]
dir  docs
file README.md
dir  src
[
  'README.md',
  'docs',
  'docs/guide.md',
  'src',
  'src/index.ts',
  'src/utils',
  'src/utils/math.test.ts',
  'src/utils/math.ts'
]
[ 'src/index.ts', 'src/utils/math.test.ts', 'src/utils/math.ts' ]
[ 'src/utils/math.test.ts' ]
[
  [ 'docs/guide.md', 7 ],
  [ 'README.md', 6 ],
  [ 'src/index.ts', 10 ],
  [ 'src/utils/math.test.ts', 10 ],
  [ 'src/utils/math.ts', 10 ]
]
[ 'README.md', 'src' ]
ENOENT
```

---

[← Previous: Files](85-files.md) · [Contents](../README.md) · [Next: Paths →](87-paths.md)
