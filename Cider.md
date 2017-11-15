Your `shadow-cljs.edn` should look like as blow, then invoke cider-connect from emacs.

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