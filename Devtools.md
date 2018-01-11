TODO: add all `:devtools` keys to the following example

```clj
 :devtools
 {
  ;; enable auto-reload 
  :autoload true 
  
  ;; calls a function before reloading
  :before-load my.app/stop
  
  ;; calls a functions after reloading
  :after-load my.app/start

  ;; enable pushstate routes for dev server (returns index.html for not-found routes)
  :http-handler shadow.http.push-state/handle

  ;; preloads the given namespaces, only in dev
  :preloads [some-ns.core]

  ;; load scripts using `fetch` instead of the default closure debug loader
  :async-require true
 }
```

If either `:before-load` or `:after-load` is specified, :autoload will be automatically enabled.
See [Live Reload](ClojureScript-for-the-browser#live-reloading)

### cljs-devtools

If cljs-devtools is on the classpath, it will be automatically included in `:preloads` (added in `2.0.130`). Eg:

```clj
{:dependencies [[binaryage/devtools "0.9.8"]]}
;; nothing else is needed, cljs-devtools will be added to `dev` builds
```