> Status: draft, early. Need thheller updates.

shadow-cljs provides a `--release` task for minification and dead code elimination, which can be run with `build-id` like:

```bash
shadow-cljs --build build-id --release
```

For different targets, these might some difference.

### `:browser` target

Suppose `build-id` is `release`, namespace is `demo.main`,  the configure looks like:

```edn
{:source-paths ["src"]
 :dependencies []
 :builds {:release {:output-dir "target"
                    :target :browser
                    :modules {:main {:entries [demo.main]}}}}}
```

Where you specify:

* `:modules` *TBD*
* `:main` will be the filename of the output bundle
* `:entries` is the namespaces we need to includes

Then the command to create a release build is:

```bash
shadow-cljs --build release --release
```

The output result is a JavaScript file compiled with ClojureScript compiler and optimized with Closure Compiler, such as `target/main.js`.

### `:npm-module` target

> Experimental

To compile and optimize code that can Webpack users may need in production, you can add config:

```edn
{:source-paths ["src"]
 :dependencies []
 :builds {:npm {:target :npm-module
                :output-dir "target"
                :compiler-options {:externs ["externs.js"]}}}
```

The `build-id` here is `npm`, and for the fields,

* `:compiler-options` *TBD*
* `:externs` for externs files. It's optional but sometimes required by Closure Compiler to perform DCE. And there's a command you can try to find out where externs is needed:

```bash
shadow-cljs --build npm --check
```

Then run command to generate the files:

```bash
shadow-cljs --build npm --release
```

It will generate multiple optimized(with DCE) `.js` files in `target/` folder, which also supports CommonJS and can be consumed by Webpack.

*TBD*. Some more technical details. https://github.com/thheller/shadow-cljs/issues/24

> JS side would remain as `require("shadow-cljs/demo.foo").foo()` but the CLJS side would need to add the `:export` meta to anything that should be accessible from the outside, ie. `(defn ^:export foo [] ..)`.

### Other targets

Guess we don't need minification for Node.js code in `:node-script` `:node-library` targets.
