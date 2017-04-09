You only need to add `shadow-devtools` to your `project.clj` `:dependencies`.

You can find the latest version here:

[![Clojars Project](https://img.shields.io/clojars/v/thheller/shadow-devtools.svg)](https://clojars.org/thheller/shadow-devtools)

I recommend to use the `:dev` profile, this is not a `:plugin`.

The classpath of your project will be used to search for `.cljs` files. There is no other dedicated configuration for `shadow-devtools` in `project.clj`. If you have a dedicated directory for your `.cljs` files add that to your `:source-paths`.

An example project can be found here:
https://github.com/thheller/shadow-devtools-example

```clojure
(defproject my/awesome-project "0.0.1"
  ;; ...
  
  :dependencies
  [[org.clojure/clojure "1.9.0-alpha15"]]

  :source-paths
  ["src/main"]

  :profiles
  {:dev
   {:source-paths
    ["src/dev"]
    :dependencies
    [[thheller/shadow-devtools "0.1.20170408"]]}})
```

### From the command line:

Start a `:dev` mode build with a REPL and live-reload:
```
lein run -m shadow.cljs.devtools.cli/dev <build-id>
```

Just compile `:dev` mode once, no REPL or live-reload:
```
lein run -m shadow.cljs.devtools.cli/once <build-id>
```

Create a `:release` mode optimized build:
```
lein run -m shadow.cljs.devtools.cli/release <build-id>
```

