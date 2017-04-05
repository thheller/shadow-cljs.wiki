# Introduction

All builds are configured in a `shadow-cljs.edn` file in your project root (next to `project.clj`). It is expected to contain a vector of maps. Each map must at least have an `:id` and a `:target`. Every other entry in the build config depends on the chosen `:target`.

The `:target` describes where you want your build to run. `shadow-devtools` by default defines `:browser`, `:node-library` and `:node-script` but you can easily add custom targets (or modify the defaults).

`:dev` mode builds will compile with `{:optimizations :none}`, source maps and all other development time goodies (REPL, live-reload, ...). It attempts to inject all `:dev` related things for you, so there should be no need to configure any development stuff inside your code.

`:release` mode will apply `:optimizations` suitable for the `:target` (ie. `:advanced` for the browser, `:simple` for `node.js`). It will also apply all other options meant for production builds so you don't have to worry about them. `:dev` related things are not included of course.

This page only describes how to run the compiler, please refer to the dedicated `:target` pages for details about the configuration:

- [ClojureScript for the browser](ClojureScript-for-the-browser) for the `:browser` target.
- [ClojureScript for node.js scripts](ClojureScript-for-node.js-scripts) for the `:node-script` target.
- [ClojureScript for node.js libraries](ClojureScript-for-node.js-libraries) for the `:node-library` target.
- TBD: ClojureScript with react-native


# Usage

[![Clojars Project](https://img.shields.io/clojars/v/thheller/shadow-devtools.svg)](https://clojars.org/thheller/shadow-devtools)

There are several ways to run `shadow-devtools`. They all start by adding the library to your `project.clj` `:dependencies`.

```clojure
[thheller/shadow-devtools "0.1.2017040316"]
```

I recommend to use the `:dev` profile, this is not a `:plugin`.

The classpath of your project will be used to search for `.cljs` files. There is no other dedicated configuration for `shadow-devtools` in `project.clj`. If you have a dedicated path for your `.cljs` files add that directory to your `:source-paths`.

TBD: add example `project.clj`.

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

### REPL

```clojure
(require '[shadow.cljs.devtools.api :as cljs])

(cljs/once {:build :your-build-id})
;; or
(cljs/release {:build :your-build-id})
```

The `shadow.cljs.devtools.api/dev` fn will turn your REPL into a CLJS REPL and auto-compile your project in the background:
```
(cljs/dev {:build :your-build-id})

```

You can stop the build worker by exiting the REPL, just type `:repl/quit` or `:cljs/quit` which will drop you back down the the CLJ REPL you started with.

This **DOES NOT WORK** while in nREPL unless your nREPL client supports `needs-input`.

You may want to use a `clojure.main` REPL instead:
```
lein run -m clojure.main
```

I recommend using `rlwrap`. `Cursive` also supports starting a `clojure.main` REPL.

```
rlwrap lein run -m clojure.main
```

### Embedded (dev only)

Embedded mode is about background worker management. A Worker is responsible for compiling your build on file changes and handling the REPL. You may start one worker per build, they can run in parallel.

```clojure
(require '[shadow.cljs.devtools.embedded :as cljs])
(cljs/start-worker :your-build-id)
```

You can open a REPL for that worker at any point:
```clojure
(cljs/repl :your-build-id)
```
You can exit that REPL with `:repl/quit`. The worker will remain running.

(The above `clojure.main`/`nREPL` limitation applies here as well)

Stop one particular build:
```clojure
(cljs/stop-worker :your-build-id)
```

Stop all builds:
```clojure
(cljs/stop!)
```
