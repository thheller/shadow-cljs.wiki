This create a `.js` file intended to be consumed via the normal `node.js` `require` mechanism.

As [:node-script](ClojureScript-for-node.js-scripts) this will only create the file specified in `:output-to`. The `:exports` map maps CLJS vars to the name they should be exported to.

```clojure
[{:id :library
  :target :node-library
  :output-to "out/demo-library/lib.js"
  :exports
  {:hello demo.lib/hello}}]
```

And then consume it via
```
cd out/demo-library
node
> var x = require('./lib');
undefined
> x.hello()
hello
'hello'
```

While in development `shadow-devtools` requires 2 dependencies which you can install via `npm`.

A `:release` mode build does not need these dependencies.

In the directory of `:output-to` create a `package.json` (or use `npm` to create it for you).

```json
{
  "devDependencies": {
    "source-map-support": "^0.4.14",
    "ws": "^2.2.3"
  }
}
```
