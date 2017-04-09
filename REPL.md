Once you have a REPL running with the required dependency you can use it to run everything `shadow-devtools` provides.

### REPL

```clojure
(require '[shadow.cljs.devtools.api :as cljs])

(cljs/once :your-build-id)
;; or
(cljs/release :your-build-id)
```

The `shadow.cljs.devtools.api/dev` fn will turn your REPL into a CLJS REPL and auto-compile your project in the background:
```clojure
(cljs/dev :your-build-id)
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
