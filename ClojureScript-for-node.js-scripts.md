### This is outdated. Please refer to [:node-script](https://shadow-cljs.github.io/docs/UsersGuide.html#target-node-script) section in the User's Guide instead.

Please refer to the [README](https://github.com/thheller/shadow-cljs/blob/master/README.md) for details on how to use the compiler. This page only covers the configuration part.

### Code

```clojure
(ns demo.script)

(defn main [& cli-args]
  (prn "hello world"))
```

### Config

```clojure
[{:id :script
  :target :node-script
  :main demo.script/main
  :output-to "out/demo-script/script.js"
  }]
```

When compiled this results in a standalone `out/demo-script/script.js` file intended to be called via `node script.js <command line args>`. It will call the `(demo.script/main <command line args>)` function on startup.

This only ever produces the file specified in `:output-to` all other support files will be written to a temporary support directory in `:dev` mode. In `:release` mode the file is completely standalone and does not require anything else.

While in development `shadow-cljs` requires 2 dependencies for the REPL and live-reloading of your code. You can install these via `npm` or copy create the file manually.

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

The [demo.script](https://github.com/thheller/shadow-cljs/blob/master/src/dev/demo/script.cljs) includes an example setup to make the live-reloading work. Given the nature of most `node.js` libraries some live-reloading might not work too well.
