Suppose we need to stopify a program, but want to leave its dependencies intact. If we apply Webpack before Stopify, the entire bundle (including dependencies) will get stopified. However, if we use Stopify as a Webpack plugin, we can choose which files should be stopified.

Stopify is written as a Babel plugin, therefore it is easy to turn into a Webpack plugin using [Babel Loader](https://github.com/babel/babel-loader). Right now, the plugin is internal to the Stopify package, so you need to fully specify all options and the plugin path as shown below.

```javascript
const stopifyPlugin = require('stopify/dist/src/stopify/stopifyCallCC').plugin;

const opts = {
  getters: false,
  debug: false,
  captureMethod: 'lazy',
  newMethod: 'direct',
  es: 'sane',
  hofs: 'builtin',
  jsArgs: 'simple',
  requireRuntime: false,
  noWebpack: true
};

module.exports = {
  entry: './index.js',
  output: {
    filename: './index.bundle.js'
  },
  module: {
    rules: [ {
      test: /\.js$/,
      // Exclude dependencies from stopification here
      exclude: /node_modules/, 
      loader: 'babel-loader',
      options: {
        plugins: [[stopifyPlugin, opts]],
        babelrc: false,
      }
    } ]
  },
  node: {
    global: false,
    Buffer: false,
    'fs': 'empty',
    'path': 'empty',
    child_process: 'empty'
  }
};
```

For a complete example, see this [Gist](https://gist.github.com/arjunguha/c8c565405cda9233690ab1216db2a894)

**Warning:** A stopified function can freely invoke a function in a module that is not stopified. However, if an unstopified function calls back to stopified code, an error may occur if the runtime system tries to suspend execution while the unstopified function is on the stack. At the moment, the only solution is to refactor the program to avoid this case. However, we could add a low-level flag that temporarily disables suspension.
