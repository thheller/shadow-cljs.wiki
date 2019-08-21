Your `shadow-cljs.edn` should look like as below, then invoke cider-connect from emacs.

When you connect to the nREPL it will start out as CLJ. You can select a running build which will switch the nREPL session to CLJS. Either by calling the fake piggieback fn or the "official" API.

``` clj
(cemerick.piggieback/cljs-repl :id-of-build)
;; or
(shadow.cljs.devtools.api/nrepl-select :id-of-build)
```

You can now eval code using `C-c C-c` (eval a block), `C-x C-e` (eval sexp), or `C-c C-k` (eval buffer). If you see an error like "`cider-load-buffer' needs a ClojureScript REPL", you need to hit enter once in the repl buffer. Emacs will now recognize that you have a cljs repl buffer and evals should be working.

Read more on https://github.com/thheller/shadow-cljs/issues/62.

``` clj
 :dependencies
 [[cider/cider-nrepl "0.16.0-SNAPSHOT"]]

 :nrepl
 {:port 8202}
```

`shadow-cljs` will add the required `cider-nrepl` middleware when it finds `cider.nrepl` on your classpath, ie. in your dependencies.

### Launching server via Emacs

In later versions of CIDER (0.20.0+ at time of writing), you can have Emacs automatically inject the CIDER dependencies by running `M-x cider-jack-in-cljs`. If prompted for which REPL to use, select `shadow-cljs`. If prompted for the build, select the desired one (generally `app` by convention.)

You may be prompted to launch the server's page in your browser & you should see something similar to this output.

``` clj
[:app] Configuring build.
[:app] Compiling ...
[:app] Build completed. (617 files, 1 compiled, 0 warnings, 4.34s)
To quit, type: :cljs/quit
user> [:selected :app]
cljs.user> 
```

### Pretty Printing (pprint)

To get formatted EDN at the CIDER REPL, set the following in your `shadow-cljs.edn`

``` clj
{:builds {:app {:devtools {:repl-pprint true}}}}
```

### More

See the [Shadow CLJS User's Guide for CIDER.](https://shadow-cljs.github.io/docs/UsersGuide.html#cider)