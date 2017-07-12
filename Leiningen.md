`shadow-cljs` is built as a Clojure library, which means you can use it directly from `lein` without installing the CLI command via `npm`.

You only need to add `shadow-cljs` to your `project.clj` `:dependencies`.

You can find the latest version here:

[![Clojars Project](https://img.shields.io/clojars/v/thheller/shadow-cljs.svg)](https://clojars.org/thheller/shadow-cljs)

The classpath of your project will be used to search for `.cljs` files. There is no other dedicated configuration for `shadow-cljs` in `project.clj`. If you have a dedicated directory for your `.cljs` files add that to your `:source-paths`.


### From the command line:

Command line options:
```
lein run -m shadow.cljs.devtools.cli help
```

Start a `:dev` mode build with a REPL and live-reload:
```
lein run -m shadow.cljs.devtools.cli watch build-id
```

Just compile `:dev` mode once, no REPL or live-reload:
```
lein run -m shadow.cljs.devtools.cli compile build-id
```

Create a `:release` mode optimized build:
```
lein run -m shadow.cljs.devtools.cli release build-id
```

# CLI Integration

The `shadow-cljs` can also use `lein` to run your commands by adding a `:lein` entry to your `shadow-cljs.edn` config.

```clojure
{:lein {:profile "+cljs"}
 :builds {...}}
```

This will execute all `shadow-cljs` commands via `lein` instead of launching its own JVM.

```
lein with-profile +cljs run -m shadow.cljs.devtools.cli ...
```

The `:profile` is optional, `:lein true` or `:lein {}` is enough to just enable `lein` support. When `:lein` is active the `:source-paths` and `:dependencies` inside `shadow-cljs.edn` will be ignored.