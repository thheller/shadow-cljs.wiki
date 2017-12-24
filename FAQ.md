### Is there a shadow-cljs equivalent for `lein deps :tree`?

Not exactly, but you can see something similar by generating a pom file, and then using Maven's dependency:tree command:

```
shadow-cljs pom; 
mvn dependency:tree;
```

### Can I specify options that should _only_ take effect in `dev` or `release` mode?

Inside a build's config map, you may nest additional, mode-specific config values under `:dev` or `:release` keys. These override values should be in a map (of the same 'shape' as any other build config), which will only take effect in `dev` or `release` mode. 

Example:

```clojure
;; shadow-cljs.edn configuration
{:source-paths ["src"]
 :dependencies []
 :builds
 {:app
  {:target :browser
   :output-dir "public/js"
   :asset-path "/js"
   :modules {:base {:entries [my.app.core]}}
   
   ;; Here is some dev-specific config
   :dev {:compiler-options {:devcards true}}

   ;; Here is some production config
   :release {:compiler-options {:optimizations :whitespace}}}}}
```