You only need to add `shadow-cljs` to your `project.clj` `:dependencies`.

You can find the latest version here:

[![Clojars Project](https://img.shields.io/clojars/v/thheller/shadow-cljs.svg)](https://clojars.org/thheller/shadow-cljs)

The classpath of your project will be used to search for `.cljs` files. There is no other dedicated configuration for `shadow-cljs` in `project.clj`. If you have a dedicated directory for your `.cljs` files add that to your `:source-paths`.


### From the command line:

Command line options:
```
lein run -m shadow.cljs.devtools.cli -h
```

Start a `:dev` mode build with a REPL and live-reload:
```
lein run -m shadow.cljs.devtools.cli --build my-build --dev
```

Just compile `:dev` mode once, no REPL or live-reload:
```
lein run -m shadow.cljs.devtools.cli --build my-build --once
```

Create a `:release` mode optimized build:
```
lein run -m shadow.cljs.devtools.cli --build my-build --release
```

