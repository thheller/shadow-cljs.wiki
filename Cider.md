Your `shadow-cljs.edn` should look like as below, then invoke cider-connect from emacs.

When you connect to the nREPL it will start out as CLJ. You can select a running build which will switch the nREPL session to CLJS. Either by calling the fake piggieback fn or the "official" API.

``` clj
(cemerick.piggieback/cljs-repl :id-of-build)
;; or
(shadow.cljs.devtools.api/nrepl-select :id-of-build)
```

You can now eval code using `C-c C-c` (eval a block), `C-x C-e` (eval sexp), or `C-c C-k` (eval buffer). If you see an error like "`cider-load-buffer' needs a ClojureScript REPL", you need to switch the repl namespace so Emacs is aware that the repl buffer is in fact a cljs repl. Type the following in the repl buffer:

```clj
(ns cljs.user)
```

Emacs will now recognize that you have a cljs repl buffer and evals should be working.

Read more on https://github.com/thheller/shadow-cljs/issues/62.

``` clj
 :dependencies
 [[cider/cider-nrepl "0.16.0-SNAPSHOT"]]

 :nrepl
 {:port 8202}
```

`shadow-cljs` will add the required `cider-nrepl` middleware when it finds `cider.nrepl` on your classpath, ie. in your dependencies.