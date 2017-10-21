Creating custom builds just requires one function.

This function receives one argument (the compiler state) and must return this after doing its work. This function is called once for each `stage` of the compilation.

The compiler provides 3 special keys from the `shadow.cljs.devtools.compiler` namespace.

- `shadow.build/config` the build config map from your `shadow-cljs.edn` file.
- `shadow.build/mode` either `:dev` or `:release`
- `shadow.build/stage` a keyword, see below

You then specify the fully qualified name of the function as the `:target` for your build. In this case `:target build/custom`. Which namespace you put this in is up to you.

### Example

If your `:source-path` is `src` then create a `src/build.clj`.

```clojure
(ns build
  (:require [shadow.build :as build]
            [shadow.build.targets.browser :as browser]))

(defn custom [{::build/keys [stage mode config] :as state}]
  (let [state (browser/process state]
    (when (and (= :flush stage) (= :dev mode))
      (call-rsync)
    state))
```

This would call a `call-rsync` (undefined here, can do pretty much everything you want here) fn after every successful dev build.

The `state` is a clojure map representing the full `shadow-build` compiler state. TBD: open an issue if you want to know more about this.


### Compilation stages

- `:init`
- `:compile-prepare`
- `:compile-finish`
- `:optimize-prepare` (`:release` only)
- `:optimize-finish` (`:release` only)
- `:flush` 

During `:dev` the `:init` is only called once but all others may be called again in order when `autobuild` is active and files are re-compiled on change.

#### Default implementations

These may serve as an example, most of the hard work is done by `shadow-build`.

- [targets/browser.clj](https://github.com/thheller/shadow-cljs/blob/master/src/main/shadow/build/targets/browser.clj)
- [targets/node_library.clj](https://github.com/thheller/shadow-cljs/blob/master/src/main/shadow/build/cljs/devtools/targets/node_library.clj)
- [targets/node_script.clj](https://github.com/thheller/shadow-cljs/blob/master/src/main/shadow/build/cljs/devtools/targets/node_script.clj)