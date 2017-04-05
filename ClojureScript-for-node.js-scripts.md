This creates a standalone `.js` file intended to be called via `node script.js <command line args>`. It will call the `(demo.script/main <command line args>)` function on startup. This only ever produces the file specified in `:output-to` all other support files will be written to a temporary support directory in `:dev` mode. In `:release` mode the file is completely standalone and does not require anything else.

The [demo.script](https://github.com/thheller/shadow-devtools/blob/master/src/dev/demo/script.cljs) includes an example setup to make the live-reloading work. Given the nature of most `node.js` libraries some live-reloading might not work too well. The REPL should just work though.

```clojure
[{:id :script
  :target :node-script
  :main demo.script/main
  :output-to "out/demo-script/script.js"
  }]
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