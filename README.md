# TypeScript by Example

**TypeScript by Example** is a hands-on introduction to TypeScript 7 through annotated example programs: every page is one short, complete program with comments that explain each step, followed by the output you get when you run it. The book is plain Markdown, so you can read it on GitHub, in your editor, or build it into a site with any static site generator.

## How to read this book

Each of the 93 examples has the same shape:

1. A sentence or two on the idea.
2. One program, heavily commented, that you can copy into a file and run.
3. The output of running it.

The examples start from the basics and build up, but each one stands alone, so jump to whatever you need. The programs are real. Every one of them was compiled with TypeScript 7.0.2 and executed, and the output printed in the book is the output that run produced.

## Setup

You need [Node.js](https://nodejs.org) 24 or newer. The examples run directly with `node`, which erases the types and runs the code, and you use TypeScript's `tsc` to check the types.

```sh
mkdir ts-by-example && cd ts-by-example
npm init -y
npm pkg set type=module
npm install --save-dev typescript @types/node
```

Setting `"type": "module"` makes your files ES modules, which is what every example assumes. Next, create a `tsconfig.json` next to `package.json`. This is the configuration used to check every program in this book. The [tsconfig.json](examples/81-tsconfig.md) example explains each option.

```json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": ["esnext"],
    "module": "nodenext",
    "types": ["node"],
    "noEmit": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  },
  "include": ["**/*.ts"]
}
```

Now try the first example. Save it as `hello-world.ts`:

```ts
const greeting: string = "Hello, World!";
console.log(greeting);
```

```console
$ node hello-world.ts
Hello, World!
$ npx tsc
```

`node` runs the program. `npx tsc` checks the types, and prints nothing when there are none to report. Use both: Node does not check types, and `tsc` does not run your program.

## Things to know

- **Programs are named after their page.** The example "Hello World" is `hello-world.ts`, and the command shown under it is the one to run. Examples with several files label each code block with `// file: name.ts`. Put those in one empty folder.
- **`@ts-expect-error`** appears in many examples. It marks a line that the compiler rejects on purpose, followed by the error message, so that you can see what a mistake looks like and the file still compiles. Remember that Node ignores types, so the line still runs.
- **Only erasable TypeScript.** Node removes types by blanking them out, which cannot handle the few features that generate code: `enum`, `namespace` with code, constructor parameter properties, and decorators. The book avoids them and shows the alternatives. See [Enums](examples/55-enums.md) and [Running TypeScript](examples/83-running-typescript.md).
- **What is new in TypeScript 7** is collected on [one page](examples/84-typescript-7.md): the native compiler, the new defaults, the removed options, and how to migrate.
- **Output is repeatable.** The examples avoid printing timings and random values, so you should see exactly what the book shows.

## Contents

### Basics

1. [Hello World](examples/01-hello-world.md)
2. [Values](examples/02-values.md)
3. [Variables](examples/03-variables.md)
4. [Type Inference](examples/04-type-inference.md)
5. [Literal Types](examples/05-literal-types.md)
6. [If/Else](examples/06-if-else.md)
7. [Switch](examples/07-switch.md)
8. [For](examples/08-for.md)
9. [For Of and For In](examples/09-for-of-and-for-in.md)
10. [Functions](examples/10-functions.md)
11. [Optional and Default Parameters](examples/11-optional-and-default-parameters.md)
12. [Rest Parameters](examples/12-rest-parameters.md)
13. [Function Types](examples/13-function-types.md)
14. [Function Overloads](examples/14-function-overloads.md)
15. [Closures](examples/15-closures.md)
16. [Recursion](examples/16-recursion.md)
17. [This](examples/17-this.md)

### Collections and Data

18. [Arrays](examples/18-arrays.md)
19. [Tuples](examples/19-tuples.md)
20. [Objects](examples/20-objects.md)
21. [Index Signatures](examples/21-index-signatures.md)
22. [Maps](examples/22-maps.md)
23. [Sets](examples/23-sets.md)
24. [Destructuring](examples/24-destructuring.md)
25. [Spread](examples/25-spread.md)
26. [Readonly](examples/26-readonly.md)
27. [Strings](examples/27-strings.md)
28. [String Formatting](examples/28-string-formatting.md)
29. [Regular Expressions](examples/29-regular-expressions.md)
30. [JSON](examples/30-json.md)
31. [Sorting](examples/31-sorting.md)
32. [Numbers](examples/32-numbers.md)
33. [Time](examples/33-time.md)

### The Type System

34. [Type Aliases](examples/34-type-aliases.md)
35. [Interfaces](examples/35-interfaces.md)
36. [Union Types](examples/36-union-types.md)
37. [Intersection Types](examples/37-intersection-types.md)
38. [Narrowing](examples/38-narrowing.md)
39. [Discriminated Unions](examples/39-discriminated-unions.md)
40. [Type Predicates](examples/40-type-predicates.md)
41. [Assertion Functions](examples/41-assertion-functions.md)
42. [Unknown and Any](examples/42-unknown-and-any.md)
43. [Never and Exhaustiveness](examples/43-never-and-exhaustiveness.md)
44. [Generics](examples/44-generics.md)
45. [Generic Constraints](examples/45-generic-constraints.md)
46. [Keyof and Typeof](examples/46-keyof-and-typeof.md)
47. [Indexed Access Types](examples/47-indexed-access-types.md)
48. [Conditional Types](examples/48-conditional-types.md)
49. [Infer](examples/49-infer.md)
50. [Mapped Types](examples/50-mapped-types.md)
51. [Template Literal Types](examples/51-template-literal-types.md)
52. [Utility Types](examples/52-utility-types.md)
53. [Satisfies](examples/53-satisfies.md)
54. [Branded Types](examples/54-branded-types.md)
55. [Enums](examples/55-enums.md)

### Classes and Iteration

56. [Classes](examples/56-classes.md)
57. [Access Modifiers](examples/57-access-modifiers.md)
58. [Inheritance](examples/58-inheritance.md)
59. [Abstract Classes](examples/59-abstract-classes.md)
60. [Implements](examples/60-implements.md)
61. [Accessors](examples/61-accessors.md)
62. [Static Members](examples/62-static-members.md)
63. [Iterators](examples/63-iterators.md)
64. [Generators](examples/64-generators.md)

### Errors and Resources

65. [Errors](examples/65-errors.md)
66. [Custom Errors](examples/66-custom-errors.md)
67. [Result Types](examples/67-result-types.md)
68. [Resource Management](examples/68-resource-management.md)

### Asynchronous Code

69. [Promises](examples/69-promises.md)
70. [Async/Await](examples/70-async-await.md)
71. [Promise Combinators](examples/71-promise-combinators.md)
72. [Async Iterators](examples/72-async-iterators.md)
73. [Abort and Timeouts](examples/73-abort-and-timeouts.md)
74. [Event Emitter](examples/74-event-emitter.md)
75. [HTTP Server](examples/75-http-server.md)
76. [HTTP Client](examples/76-http-client.md)

### Modules and Tooling

77. [Modules](examples/77-modules.md)
78. [Type-Only Imports](examples/78-type-only-imports.md)
79. [Dynamic Imports](examples/79-dynamic-imports.md)
80. [Declaration Files](examples/80-declaration-files.md)
81. [tsconfig.json](examples/81-tsconfig.md)
82. [Compiling](examples/82-compiling.md)
83. [Running TypeScript](examples/83-running-typescript.md)
84. [TypeScript 7](examples/84-typescript-7.md)

### The Node.js Standard Library

85. [Files](examples/85-files.md)
86. [Directories](examples/86-directories.md)
87. [Paths](examples/87-paths.md)
88. [Environment Variables](examples/88-environment-variables.md)
89. [Command-Line Arguments](examples/89-command-line-arguments.md)
90. [Testing](examples/90-testing.md)
91. [Random Numbers and Hashing](examples/91-random-and-hashing.md)
92. [Encoding](examples/92-encoding.md)
93. [URLs](examples/93-urls.md)

## What this book does not cover

- Frameworks and JSX (React, Vue, Svelte, Angular) and bundlers.
- Decorators, `enum`, and `namespace`, since Node cannot run them without a compile step.
- The compiler API. TypeScript 7.0 does not ship one yet. See [TypeScript 7](examples/84-typescript-7.md).
- Browser APIs. The runtime examples use Node.js.

## License

This book is released under the [MIT License](LICENSE). You may use, copy, and adapt the text and the code.
