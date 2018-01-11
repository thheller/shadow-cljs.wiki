TODO: explan `:devtools` key in a build-options map 

```clj
 :devtools
 {
  ;; enable auto-reload 
  :autoload true 
  
  ;; calls a function before reloading
  :before-load my.app/stop
  
  ;; calls a functions after reloading
  :after-load my.app/start}
```

If either `:before-load` or `:after-load` is specified, :autoload will be automatically enabled.
See [Live Reload](ClojureScript-for-the-browser#live-reloading)

