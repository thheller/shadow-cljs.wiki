Once you have a REPL running with the required dependency you can use it to run everything `shadow-cljs` provides.

### REPL

```clojure
(require '[shadow.cljs.devtools.api :as shadow])

(shadow/once :your-build-id)
;; or
(shadow/release :your-build-id)
```

*Note*: you don't need to `require` in a socket `clj-repl`, the `shadow` alias should already be available.

The `shadow.cljs.devtools.api/dev` fn will turn your REPL into a CLJS REPL and auto-compile your project in the background:
```clojure
(shadow/dev :your-build-id)
```

You can stop the build worker by exiting the REPL, just type `:repl/quit` or `:cljs/quit` which will drop you back down the the CLJ REPL you started with.

This **DOES NOT WORK** while in nREPL unless your nREPL client supports `needs-input`.

You may want to use a `clojure.main` REPL instead:
```console
lein run -m clojure.main
```

I recommend using `rlwrap`. `Cursive` also supports starting a `clojure.main` REPL.

```console
rlwrap lein run -m clojure.main
```

### Embedded (dev only)

Embedded mode is about background worker management. A Worker is responsible for compiling your build on file changes and handling the REPL. You may start one worker per build, they can run in parallel.

```clojure
(require '[shadow.cljs.devtools.embedded :as shadow])
(shadow/start-worker :your-build-id)
```

You can open a REPL for that worker at any point:
```clojure
(shadow/repl :your-build-id)
```
You can exit that REPL with `:repl/quit`. The worker will remain running.

(The above `clojure.main`/`nREPL` limitation applies here as well)

Stop one particular build:
```clojure
(shadow/stop-worker :your-build-id)
```

Stop all builds:
```clojure
(shadow/stop!)
```

#### Command Line Launchers

The command line switches `clj-repl | cljs-repl| node-repl` allow you to bootstrap workers (and REPLs) without a hunch:

```console
shadow-cljs cljs-repl your-build-id
```

The above command will start a worker and a REPL for the given build-id. The REPL will be waiting for the JS runtime to be connected and until you do that, you will always only see the following:

```console
[0:0]~cljs.user=> (require 'logpoc.core)
There is no connected JS runtime.
```

How to connect the runtime depends on the `:target` of your build. Either you launch a browser loading the compiled JavaScript or you launch something like `node compiled.js`.

As convenience for the latter, the provided [`node-repl` build-id](https://github.com/thheller/shadow-cljs/blob/1.0.20170728/src/main/shadow/cljs/devtools/server/repl_impl.clj#L131-L136) handles calling `node` for you and therefore connects the JS runtime directly:

```
$ yarn shadow-cljs node-repl
yarn shadow-cljs v0.27.5
warning package.json: No license field
$ "/home/user/project/node_modules/.bin/shadow-cljs" "node-repl"
shadow-cljs - config: /home/user/project/shadow-cljs.edn version: 1.0.20170803
shadow-cljs - starting ...
shadow-cljs - server running at http://localhost:43284
shadow-cljs - socket repl running at localhost:40085
shadow-cljs - nrepl running at localhost/127.0.0.1:35270
shadow-cljs - starting node-repl
[:node-repl] Configuring build.
[:node-repl] Compiling ...
[:node-repl] Build completed. (28 files, 1 compiled, 0 warnings, 0.88s)
[0:0]~cljs.user=> JS runtime connected.
```