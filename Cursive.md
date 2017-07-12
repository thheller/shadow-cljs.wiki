Cursive currently does not recognize the `shadow-cljs.edn` config file and will not pick up the `:dependencies` or `:source-paths`.

In order to be able to edit code using Cursive you will need to create a dummy `project.clj`.

```
(defproject your/project "0.0.0"
  :dependencies
  [[thheller/shadow-cljs "1.0.20170629"]]

  :source-paths
  ["src"])
```

You must repeat the `:dependencies` from `shadow-cljs.edn` here so that Cursive can find them.

You can also tell the `shadow-cljs` command to use [Leiningen](https://github.com/thheller/shadow-cljs/wiki/Leiningen) directly by setting `:lein true` in your `shadow-cljs.edn`. In that case the `:dependencies` and `:source-paths` of `lein` will be used.

I hope to see support for `shadow-cljs` in Cursive at some point.

- https://github.com/cursive-ide/cursive/issues/1804

