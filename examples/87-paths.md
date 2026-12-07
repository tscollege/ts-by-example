# Paths

Never build file paths by gluing strings together. Separators differ between operating systems, and `..` segments need resolving. The `node:path` module does it correctly. This example uses the `posix` flavor so that the output is the same on every machine. On Windows, `path` uses backslashes by default.

```ts
import path from "node:path";
import { fileURLToPath, pathToFileURL } from "node:url";

const p = path.posix;

// `join` glues segments together with the right separator and
// normalizes `.` and `..`.
console.log(p.join("src", "utils", "math.ts"));
console.log(p.join("/project", "src", "..", "lib", "./index.ts"));

// `resolve` builds an absolute path, processing arguments right to
// left until it has one. Starting at the current directory otherwise.
console.log(p.resolve("/project", "src", "../lib"));
console.log(p.resolve("/a", "/b", "c"));

// Take a path apart.
const file = "/home/ada/docs/report.final.pdf";
console.log(p.dirname(file));
console.log(p.basename(file));
console.log(p.basename(file, ".pdf"));
console.log(p.extname(file));

// `parse` gives all the pieces as an object, and `format` puts them
// back together.
const parsed = p.parse(file);
console.log(parsed);
const { base: _base, ...withoutBase } = parsed;
console.log(p.format({ ...withoutBase, ext: ".txt" }));

// Check and convert.
console.log(p.isAbsolute("/usr"), p.isAbsolute("usr"));
console.log(p.normalize("/a//b/../c/."));
console.log(p.relative("/project/src", "/project/lib/index.ts"));

// Separators of the current platform.
console.log(path.sep === "/" || path.sep === "\\", path.delimiter === ":" || path.delimiter === ";");

// Where is this file? ES modules have no `__dirname`, but they have
// `import.meta.dirname` and `import.meta.filename`.
console.log(path.basename(import.meta.filename), path.isAbsolute(import.meta.dirname));

// Build a path relative to the current file, not to the working
// directory, which depends on where the program was started.
const dataFile = path.join(import.meta.dirname, "data", "users.json");
console.log(path.relative(import.meta.dirname, dataFile));

// Convert between file paths and `file:` URLs, which is what
// `import.meta.url` gives you.
const url = pathToFileURL("/tmp/some file.txt");
console.log(url.href);
console.log(fileURLToPath(url));

// Never trust a user-supplied path blindly. Resolve it against a base
// and check that it stayed inside.
function safeJoin(base: string, userPath: string): string {
  const resolved = p.resolve(base, userPath);
  if (!resolved.startsWith(base + "/")) {
    throw new Error(`path escapes the base directory: ${userPath}`);
  }
  return resolved;
}
console.log(safeJoin("/srv/files", "images/cat.png"));
try {
  safeJoin("/srv/files", "../../etc/passwd");
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}
```

```console
$ node paths.ts
src/utils/math.ts
/project/lib/index.ts
/project/lib
/b/c
/home/ada/docs
report.final.pdf
report.final
.pdf
{
  root: '/',
  dir: '/home/ada/docs',
  base: 'report.final.pdf',
  ext: '.pdf',
  name: 'report.final'
}
/home/ada/docs/report.final.txt
true false
/a/c
../lib/index.ts
true true
paths.ts true
data/users.json
file:///tmp/some%20file.txt
/tmp/some file.txt
/srv/files/images/cat.png
path escapes the base directory: ../../etc/passwd
```

---

[← Previous: Directories](86-directories.md) · [Contents](../README.md) · [Next: Environment Variables →](88-environment-variables.md)
