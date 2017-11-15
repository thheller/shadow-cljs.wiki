Your `shadow-cljs.edn` should look like as blow, then invoke cider-connect from emacs.

When you connect to the nREPL it will start out as CLJ. You can select a running build which will switch the nREPL session to CLJS. Either by calling the fake piggieback fn or the "official" API.

``` clj
(cemerick.piggieback/cljs-repl :id-of-build)
;; or
(shadow.cljs.devtools.api/nrepl-select :id-of-build)
```

Read more on https://github.com/thheller/shadow-cljs/issues/62.

``` clj
 :dependencies
 [[cider/cider-nrepl "0.16.0-SNAPSHOT"]]

 :nrepl
 {:port 8202
  :middleware
  [cider.nrepl/wrap-apropos
   cider.nrepl/wrap-classpath
   cider.nrepl/wrap-complete
   cider.nrepl/wrap-debug
   cider.nrepl/wrap-enlighten
   cider.nrepl/wrap-format
   cider.nrepl/wrap-info
   cider.nrepl/wrap-inspect
   cider.nrepl/wrap-macroexpand
   cider.nrepl/wrap-ns
   cider.nrepl/wrap-out
   cider.nrepl/wrap-pprint
   cider.nrepl/wrap-pprint-fn
   cider.nrepl/wrap-refresh
   cider.nrepl/wrap-resource
   cider.nrepl/wrap-spec
   cider.nrepl/wrap-stacktrace
   cider.nrepl/wrap-test
   cider.nrepl/wrap-trace
   cider.nrepl/wrap-tracker
   cider.nrepl/wrap-undef
   cider.nrepl/wrap-version]}

```