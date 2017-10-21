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

### Connecting to a Shadow REPL

In order to connect to a REPL in Cursive you have to create a new so called Configuration. Historically you have two Clojure REPL configurations: Local or Remote.

In case of `shadow-cljs clj-repl | cljs-repl | node-repl` you will need a Remote configuration. First of all launch the command in a terminal (the Cursive terminal is fine too):

```bash
yarn shadow-cljs clj-repl
yarn shadow-cljs v0.27.5
$ "/home/user/git/project/node_modules/.bin/shadow-cljs" "clj-repl"
shadow-cljs - config: /home/user/git/project/shadow-cljs.edn version: 1.0.20170803
shadow-cljs - starting ...
shadow-cljs - server running at http://localhost:33994
shadow-cljs - socket repl running at localhost:38488
shadow-cljs - nrepl running at localhost/127.0.0.1:45119
shadow-cljs - REPL - see (help), :repl/quit to exit
[1:0]~shadow.user=>
```

Then select "Connect to a server" and write the corresponding nRepl port (`38488` above, which can also be found in ` target/shadow-cljs`).

[[https://raw.githubusercontent.com/wiki/thheller/shadow-cljs/images/Cursive-Configurations-REPL-port.png|alt=cursive-configurations-repl-port]]

If you are starting and stopping frequently, setting the port every time can be a bit inconvenient, so you might want to do:

```bash
$ ln -sv target/shadow-cljs/nrepl.port .nrepl-port
```

And select the "Use Leiningen REPL port" instead.
