### This is outdated. Please refer to [:node-library](https://shadow-cljs.github.io/docs/UsersGuide.html#target-node-library) section in the User's Guide instead.

This example creates a `lib.js` file intended to be consumed via the normal `node.js` `require` mechanism.

Please refer to the [README](https://github.com/thheller/shadow-cljs/blob/master/README.md) for details on how to use the compiler. This page only covers the configuration part.

### Code

```clojure
(ns demo.lib)

(defn hello []
  (prn "hello")
  "hello")
```

### Configuration

```clojure
{:id :library
 :target :node-library
 :output-to "out/demo-library/lib.js"
 :exports
 {:hello demo.lib/hello}}
```

### Runtime

```
cd out/demo-library
node
> var x = require('./lib');
undefined
> x.hello()
hello
'hello'
```

As [:node-script](ClojureScript-for-node.js-scripts) this will only create the file specified in `:output-to`. The `:exports` map maps CLJS vars to the name they should be exported to.


While in development `shadow-cljs` requires 2 dependencies which you can install via `npm`.

In the directory of `:output-to` create a `package.json` (or use `npm` to create it for you).

```json
{
  "devDependencies": {
    "source-map-support": "^0.4.14",
    "ws": "^2.2.3"
  }
}
```

A `:release` mode build does not need these dependencies.

