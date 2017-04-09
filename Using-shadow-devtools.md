# Introduction

All builds are configured in a `shadow-cljs.edn` file in your project root. It is expected to contain a vector of maps. Each map must at least have an `:id` and a `:target`. Every other entry in the build config depends on the chosen `:target`.

The `:target` describes where you want your build to run. `shadow-devtools` by default defines `:browser`, `:node-library` and `:node-script` but you can easily add custom targets (or modify the defaults).

`:dev` mode builds will compile with `{:optimizations :none}`, source maps and all other development time goodies (REPL, live-reload, ...). It attempts to inject all `:dev` related things for you, so there should be no need to configure any development stuff inside your code.

`:release` mode will apply `:optimizations` suitable for the `:target` (ie. `:advanced` for the browser, `:simple` for `node.js`). It will also apply all other options meant for production builds so you don't have to worry about them. `:dev` related things are not included of course.

This page only describes how to run the compiler, please refer to the dedicated `:target` pages for details about the configuration:

- [Compiling for the browser](ClojureScript-for-the-browser) for the `:browser` target.
- [Compiling node.js scripts](ClojureScript-for-node.js-scripts) for the `:node-script` target.
- [Compiling node.js libraries](ClojureScript-for-node.js-libraries) for the `:node-library` target.
- TBD: Compiling for react-native

# Usage

`shadow-devtools` is implemented as a library, it is not a plugin for a build tool. Basically anything that is able to execute Clojure code can be used with this library.

Please see the dedicated pages for the most common build tools

- [Leiningen](Leiningen)
- [Boot](Boot)
- [Standalone](Standalone) (just Java, no build tool).

Once you have the required dependency you may either use the commands the build tools describe or you can run everything via a Clojure [REPL](REPL).
