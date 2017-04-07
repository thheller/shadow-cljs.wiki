Creating custom builds just requires one function.

This function receives one argument (the compiler state) and must return this after doing its work. This function is called once for each `stage` of the compilation.

The compiler provides 3 special keys from the `shadow.cljs.devtools.compiler` namespace.

- `shadow.cljs.devtools.compiler/config` the build config map from your `shadow-cljs.edn` file.
- `shadow.cljs.devtools.compiler/mode` either `:dev` or `:release`
- `shadow.cljs.devtools.compiler/stage` a keyword, see below

You then specify the fully qualified name of the function as the `:target` for your build. In this case `:target build/custom`. Which namespace you put this in is up to you.

### Example

```clojure
(ns build
  (:require [shadow.cljs.devtools.compiler :as comp]
            [shadow.cljs.devtools.targets.browser :as browser]
            [shadow.cljs.build :as cljs]))

(defn custom [{::comp/keys [stage mode config] :as state}]
  (when (= stage :init)
    (prn :hello-world))
  (browser/process state))
```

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

- [targets/browser.clj](https://github.com/thheller/shadow-devtools/blob/master/src/main/shadow/cljs/devtools/targets/browser.clj)
- [targets/node_library.clj](https://github.com/thheller/shadow-devtools/blob/master/src/main/shadow/cljs/devtools/targets/node_library.clj)
- [targets/node_script.clj](https://github.com/thheller/shadow-devtools/blob/master/src/main/shadow/cljs/devtools/targets/node_script.clj)