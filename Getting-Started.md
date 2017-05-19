# Installation

## node.js

```
# yarn
yarn global add shadow-cljs
# npm
npm install -g shadow-cljs

shadow-cljs -h
```

## Leiningen / Boot

[![Clojars Project](https://img.shields.io/clojars/v/thheller/shadow-devtools.svg)](https://clojars.org/thheller/shadow-devtools)

Add the [[thheller/shadow-cljs]](https://clojars.org/thheller/shadow-cljs) artifact to your `:dependencies`.

```
lein run -m shadow.cljs.devtools.cli -h

# TBD: I don't know boot
boot repl
boot.user=> (require '[shadow.cljs.devtools.cli :as cli])
boot.user=> (cli/main "-h")
```

# Compiling your ClojureScript

Since the `shadow-cljs` tool is the easiest one to use I'll use this for all examples from here on out. You may at any point substitute `shadow-cljs` with `lein run -m shadow.cljs.devtools.cli` and it should work just the same.

`shadow-cljs` will look for `.cljs` files in your `source-paths`, by default that is `src-cljs` or the ones configured in `lein` or `boot`.

Start with a fresh empty directory

```
mkdir cljs-intro
cd cljs-intro
```

ClojureScript organizes files into namespaces which means that a `demo.foo` namespace should be inside a `src-cljs/demo/foo.cljs` file. Create the `src-cljs/demo/foo.cljs` file in your favorite editor.

```clojure
(ns demo.foo)

(defn hello [who]
  (str "Hello, " who "!"))
```

Now lets compile this by calling

```
shadow-cljs --once
```

The CLJS compilation will start should end with a completed message.

```
[:npm] Build completed. (16 files, 5 compiled, 0 warnings, 7.91s)
```

You may use the generated code now by calling `node`.

```
node
> var x = require("shadow-cljs/demo.foo");
undefined
> x.hello("JS")
'Hello, JS!'
```

That is it. You just called your first CLJS function. Any CLJS namespace should be required by combining `shadow-cljs/` and the CLJS `ns` namespace.

In development you may also run

```
shadow-cljs --dev
```

which will watch your `source-paths` and re-compile all `.cljs` files when you change them.


# Configuration

`shadow-cljs` provides a few built-in build targets that provide optimized builds for a given target environment. They are configured using a `shadow-cljs.edn` config file in your project root. It is expected to contain a vector of maps. Each map must at least have an `:id` and a `:target`.

When targeting `node` you may not actually need any additional configuration and you can use everything as is. If you want something more targeted that can be packaged more easily you can use these:

- [node.js script](ClojureScript-for-node.js-scripts.md)
- [node.js library](ClojureScript-for-node.js-libraries.md)

Packaging the code to run it in a browser can either by done by

- [shadow-cljs for the Browser](ClojureScript-for-the-browser.md) 

or by any other JS tool you might have used before. Most tools should not require any special configuration and should just work if you `yarn add shadow-cljs` or `npm install shadow-cljs` into your project and compile your code using `shadow-cljs`.
 
These may help you get started

- [webpack with HMR](https://github.com/minimal-xyz/minimal-cljs-webpack-hmr)
- TBD: write more ...

# Optimizing for Production

The generic instruction is

```
shadow-cljs --build <build-id> --release
```

TBD: details ...






