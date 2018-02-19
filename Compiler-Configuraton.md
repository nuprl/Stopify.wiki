You can configure the Stopify compiler in several ways.

- **Transformation**. Stopify uses first-class continuations as a primitive
  to implement its execution control features. Stopify can represent
  continuations in several ways; the fastest approach depends on the application
  and the browser. The valid options are `lazy`, `retval`, and `eager`.
  For most cases, we recommend using `lazy`.

   There are two additional options that are only useful for benchmarking and debugging: `original` leaves the input program unchanged and `fudge` applies all transformations with the exception of continuation instrumentation.

   Command-line: `--transform`

   JavaScript API: `captureMethod`

- **Constructor encoding**. Stopify implements two mechanisms to support
   suspending execution within the dynamic extent of a constructor call.

   - The `wrapper` mechanism desugars all `new` expressions to ordinary function
      calls (using `Object.create`).

   - The `direct` mechanism keeps `new` expressions intact but instruments
     all functions to check if they are invoked as constructors 
     (using `new.target`).

  The fastest approach depends on the browser. We recommend using `wrapper`.

  Command-line: `--new`

  JavaScript API: `newMethod`

- **Implicit operations**. Stopify can suspend execution
  within user-written `valueOf()` and `toString()` methods
  that JavaScript invokes implicitly.

  For example, the following program is an infinite loop
  in JavaScript:

  ```javascript
  var x = { toString: function() { while(true) { } } };
  x + 1;
  ```

  With the implicit operations flag is set to `es5`,
  Stopify will  be able to gracefully suspend the program
  above. With the flag set to `sane`, Stopify will not be able to detect the
  the infinite loop. We have found that most source language compilers do not
  rely on implicit operations, thus it is usually safe to use `sane`.

  Command-line: `--es` (default: `sane`)

  JavaScript API: `es`

- **Arguments object aliasing.** The `arguments` object makes it difficult
  from Stopify to suspend execution. Stopify supports `arguments` in full, but
  it also supports two simple special cases that improve performance.

  - `simple`: use this option if the program (1) does not use `arguments` to
    access declared formal arguments and (2) only reads additional
    arguments using the `arguments` object.

  - `faithful`: use this option if the program (1) does not use `arguments`
    to access declared formal arguments and (2) may read or write additional
    arguments using the `arguments` object.

  - `full`: use this option for full support of JavaScript's `arguments` object.

  Command-line: `--js-args` (default: `simple`)

  JavaScript API: `jsArgs`

- **Higher-order functions.** Programs cannot use higher-order functions
  (e.g., `.map`, `.filter`, etc.) with Stopify, since Stopify cannot
  instrument native code.

  - `builtin`: with this option, Stopify assumes that the program does not
    use any native higher-order functions.

  - `fill`: with this option, Stopify rewrites programs that use native
    higher-order functions to use polyfills written in JavaScript. NOTE:
    this option requires Webpack.

  Command-line: `--hofs` (default: `builtin`)

  JavaScript API: `hofs`

- **Getters and setters**. Programs that suspend execution within
  getters/setters incur a lot  of overhead with Stopify.

  - `true`: with this option, Stopify instruments the program to support
    suspension within getters/setters.

  - `false`: with this option, Stopify assumes that the program does not
    suspend execution within getters/setters.

  Command-line: `--getters` to enable and `--no-getters` to disable
  (default: `--no-getters`)

  JavaScript API: `getters`

- **Single-stepping and breakpointing.** Stopify can support single-stepping
  and breakpointing, but this requires more instrumentation.

  Command-line: `--debug` to enable and `--no-debug` to disable
  (default `--no-debug`)

  JavaScript API: boolean flag `.debug`

- **Disable Webpack**. Some of the compile time options described above invoke
  Webpack. Use this flag to disable Webpack even if it is required. You will
  need to invoke Webpack yourself if you use this flag.

- **Node.js support.** Stopify is designed to produce programs that work in
  the browser, but it can also be helpful to run programs in Node for debugging
  and testing. For the browser, the compiler produces programs with a free
  variable `stopify` that must be bound to the runtime system. For Node.js,
  the compiler produces a program that uses `require` to load the runtime
  system.
