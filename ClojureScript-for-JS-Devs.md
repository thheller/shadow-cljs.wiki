# shadow-cljs: ClojureScript for JS devs

*Preview Version, looking for feedback via [reddit](https://www.reddit.com/r/Clojure/comments/6bgio1/shadowcljs_clojurescript_for_js_devs/) or [github issues](https://github.com/thheller/shadow-devtools/issues).*

This tool is intended for JS developers with an existing JS codebase that want to get started with ClojureScript. The aim is to provide seamless integration with existing JS tools (eg. `webpack`, `browserify`, `babel`, `create-react-app`, ...) with as little configuration as possible.

### Installation

The assumption is that you have `node` and `npm` (or `yarn`) installed.

First off you should run `npm install -g shadow-cljs` or `yarn global add shadow-cljs` to get the `shadow-cljs` command line utility.

You may also skip the global install and `npm install --save shadow-cljs` (or `yarn add shadow-cljs`) and then use `./node_modules/shadow-cljs/bin/shadow-cljs`. The examples will assume you did the global install.
 
Running the `shadow-cljs` command requires that you have a Java SDK installed and that the `java` command is available. You may run `npm install -g node-jre` to install a Java SDK via `npm`.

## Quick Start

ClojureScript organizes files into namespaces which means that a `demo.foo` namespace should be inside a `src-cljs/demo/foo.cljs` file. Where `src-cljs` is the default source path the `shadow-cljs` tool will use to look for `.cljs` files. 

To get started create `src-cljs/demo/foo.cljs` in your favorite editor.

```clojure
(ns demo.foo)

(defn hello [who]
  (str "Hello, " who "!"))
```

To compile all `.cljs` files run

```
shadow-cljs --once
```

This will compile the CLJS sources once and then exit. Running `shadow-cljs` without any additional arguments will run the CLJS compiler in `--dev` mode which means it will compile and then re-compile whenever the files change.

On the first run it will start downloading some CLJS dependencies. After doing so the compilation should start and you should end in a `Build completed.` message.

```
[:npm-module] Build completed. (16 files, 5 compiled, 0 warnings, 7.91s)
```

Now it is time to use that CLJS code by just running `node`.

```
node
> var x = require("shadow-cljs/demo.foo");
undefined
> x.hello("JS")
'Hello, JS!'
```

That is it. You just called your first CLJS function. Any CLJS namespace should be required by combining `shadow-cljs/` and the CLJS `ns` namespace.

In your CLJS code you may use any `npm` packages you have available by just calling `js/require` (eg. `(js/require "react")`).

## Configuration

`shadow-cljs` is configured by adding a `shadow-cljs` (optional) entry to your `package.json`.

The defaults are:

```
  "shadow-cljs": {
    "dependencies": [],
    "source-paths": [
      "src-cljs"
    ]
  }
```

Your JS tools should just work and require no additional configuration.

Let me know if they don't: https://github.com/thheller/shadow-devtools/issues

- TBD: explain CLJS dependencies

## Next Steps

Enjoy CLJS!
