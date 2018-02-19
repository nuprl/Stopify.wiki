You can configure the Stopify compiler in several ways.

- **Transformation**. The key primitive that Stopify uses implement first-class continuations as the main primitive to support

How should continuations be represented? The valid options are `lazy, retval, and eager. There are two additional options that are only useful for benchmarking and debugging: original leaves the input program unchanged and fudge applies all transformations with the expection of continuation instrumentation.)

--new (optional) How should Stopify handle JavaScript's new operator? Stopify can either desugar (--new wrapper) all news to ordinary function calls or leave them intact (--new direct). By default, Stopify uses desugaring.

--es (optional) Should Stopify support custom valueOf and toString methods? By default, Stopify assumes that the program does not define these methods (--es=sane). Use --es=es5 to support programs that define these methods.

--js-args (optional) How should Stopify support JavaScript's arguments object? By default, Stopify assumes that the program does not use arguments to access declared formal arguments (--js-args=simple). Use --js-args=faithful if the input program does not behave this way.

--hofs (optional) By default, Stopify assumes that the program does not use built-in higher-order functions (e.g., Array.prototype.map). Use --hofs=fill to transparently support builtin higher-order functions. NOTE: applies Webpack.

--getters (optional) By default, Stopify assumes that the program does not use JavaScript getters and setters. Use the boolean flag --getters to enable support for getters and setters and JavaScript.

--debug (optional) Set this flag if you trying to use Stopify to support single-stepping and breakpoints.

