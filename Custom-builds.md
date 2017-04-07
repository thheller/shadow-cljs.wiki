Creating custom builds just requires one function.

```clojure
(ns build
  (:require [shadow.cljs.devtools.compiler :as comp]
            [shadow.cljs.devtools.targets.browser :as browser]
            [shadow.cljs.build :as cljs]))

(defn custom [{::comp/keys [stage mode config] :as state}]
  (browser/process state))
```

You then specify the fully qualified name of the function as the `:target` for your build. In this case `:target build/custom`. Which namespace you put this in is up to your.

The function must take one argument and return this modified. You may just delegate to the default target like the example above.