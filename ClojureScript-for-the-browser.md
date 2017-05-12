This page covers the basics of everything you need to know to configure a ClojureScript build for the browser. `shadow-devtools` takes care of the most important settings for you so you just need to configure the basics.

Please refer to the [using shadow-devtools page](using-shadow-devtools) for details on how to use the compiler. This page only covers the configuration part.

## Basic example

`shadow-cljs.edn` config:

```clojure
[{:id :app
  :target :browser

  :public-dir "public/assets/app/js"
  :public-path "/assets/app/js"

  :modules
  {:main
   {:entries [my.app]}}
  }]
```

This defines the `:app` build. It defines one module named `:main`. It will contain all compiled code that was referenced by the `my.app` "entry" namespaces and its dependencies.

The compiler will produce one output file named `public/assets/app/js/main.js` which you can load in the browser using `/assets/app/js/main.js` path (via `:public-path`). The `:public-dir` is relative to your project root directory. I assume you are using a HTTP-Server to access your files, even in development. You may choose a relative `:public-path` as well but I recommend sticking to an absolute path.

**One important note:** each build requires its own `:public-dir`, you may not put multiple builds into the same directory. This directory should also be exclusively owned by the build. There should be no other files in there. While `shadow-devtools` won't delete anything it is safer to leave it alone. The reason for this is that `shadow-devtools` will create many more files than just the `main.js` during development. This includes the source maps, the original sources and the generated sources. These files all end up in `public/assets/app/js/cljs-runtime/...` and would potentially conflict with files from other builds.

You do not need to use a directory layout like the above but I recommend it since it allows you to also but other related assets for the build next to it without interfering with it. (ie. `public/assets/app/css` or `public/assets/app/img`). It also has you covered should you need room for more builds.

#### Why :modules?

All `:browser` configurations are organized into `:modules`, even if you are just using one. These are Closure Modules (not UMD or generic JS modules), they only describe the way Closure is allowed to split the code into multiple files. By default you would only get one single file after Closure `:advanced` optimizations but sometimes you want to split this to reduce the amount of code the browser has to load initially. In `shadow-devtools` the `:modules` are also used during development, it will create "pseudo" module files (ie. `app.js`). There is no need to have different HTML for `:dev` or `:release` builds, you just work with the module files and the internals are hidden.

```clojure
[{:id :app
  :target :browser

  :public-dir "public/assets/app/js"
  :public-path "/assets/app/js"

  :modules
  {:main
   {:entries [my.app]}
   :extra
   {:entries [my.app.extra]
    :depends-on #{:main}}}
  }]
```

This will produce a `main.js` and an `extra.js`. `:depends-on` defines which other modules this module depends on, you may only have one module without a `:depends-on`, that will be the `default` module. In `:dev` mode the REPL and other devtools are injected into the `default` module. Beyond that `shadow-devtools` will do its best to move dependencies as close to the edges as possible. So everything only used by `my.app.extra` will end up in output file for `:extra`. Given that the REPL has some dependencies of its own which would move them to the `default` module this is not always possible. This should not matter in the end, the `:release` mode build will use the optimal setup.


## Live-Reloading

`shadow-devtools` will automatically recompile your code in `:dev` mode but it will not automatically reload JS code for you. You may enable this by adding a bit of `:devtools` configuration to your build:

```clojure
[{:id :app
  :target :browser

  :public-dir "public/assets/app/js"
  :public-path "/assets/app/js"

  :modules
  {:main
   {:entries [my.app]}
   :extra
   {:entries [my.app.extra]
    :depends-on #{:main}}}
    
  :devtools
  {:before-load my.app/stop
   :after-load my.app/start}}]
```

`:before-load` should point to a function with no arguments that will be called before any code is reloaded. `:after-load` will be called once all files have been reloaded.

If you don't want/need those callback you may just use `:devtools {:autoload true}` to enable live-reloading.

The pattern I recommend for live reloading looks something like this:

```clojure
(ns the.app)

(defn start []
  ;; do whatever you need to start your app
  (js/console.log "start"))
  
(defn stop []
  ;; shutdown whatever start did but not init
  (js/console.log "stop"))

(defn ^:export init []
  ;; put code here that will only ever be called ONCE
  (js/console.log "init")
  ;; then call start
  (start))
```

Then configure the `:before-load` and `:after-load` as above.

In your HTML you then include the JS and call the `init` function.
 
```html
<script src="/assets/app/js/main.js"></script>
<script>my.app.init();</script>
```

This works in `:dev` and `:release` builds.

## Module Loader

The compiler supports generating the required data for `goog.module.ModuleManager` to work. It exposes a simple interface to let you load modules on-demand at runtime.

You only need to add `:module-loader true` to your build config. The loader will always be injected into the `default` module (the one everything else depends on).

At runtime you may use the `shadow.loader` namespace to load modules. You may also load a module eagerly by just using a `<script>` tag in your page.


#### Config

```clojure
[{:id :app
  :target :browser

  :public-dir "public/assets/app/js"
  :public-path "/assets/app/js"

  :module-loader true
  :modules
  {:main
   {:entries [my.app]}
   :extra
   {:entries [my.app.extra]
    :depends-on #{:main}}}
  }]
```

#### Code

```clojure
(ns my.app
  (:require [shadow.loader :as loader]))

(defn fn-to-call-on-load []
  (js/console.log "extra loaded"))
  
(defn fn-to-call-on-error []
  (js/console.log "extra load failed"))

;; use any of these in response to some user action or event

;; load a module, returns a goog.async.Deferred, use like a promise
(-> (loader/load "extra")
    (.then fn-to-call-on-load fn-to-call-on-error))

;; load many, must be a JS array, also returns goog.async.Deferred
(loader/load-many #js ["foo" "bar"])

;; load with callback
(loader/with-module "extra" fn-to-call-on-load)
    
;; check if a module is loaded
(loader/loaded? "extra")
```

#### Loader Costs

Using the loader is not without cost. It has a few dependencies which you may not be using otherwise. In my production app using `:module-loader true` adds about 8KB gzip'd to the default module. This will vary depending on how much of `goog.net`, `goog.events` you are already using. In `:dev` this will add much more due to `goog.debug` and `goog.log` but those will be removed in `:release` mode.


## Web Workers

`:modules` may also be used to generate `.js` file intended to be used as a Web Worker. You may declare any module (except the `default`) as a Web Worker by setting `:web-worker true`. The generated file will contain some additional bootstrap code which will load its dependencies automatically. The way `:modules` work also ensure that code used only by the worker will also only be in the final `.js` file for the worker. Each worker should have a dedicated CLJS namespace.

```clojure
[{:id :app
  :target :browser

  :public-dir "public/assets/app/js"
  :public-path "/assets/app/js"

  :modules
  {:main
   {:entries [my.app]}
   :extra
   {:entries [my.app.extra]
    :depends-on #{:main}}}
   :worker
   {:entries [my.app.worker]
    :depends-on #{:main}
    :web-worker true}
  }]
```

This will generate a `worker.js` file which you can use to start the Web Worker. It will have all code from the `:main` module available but not `:extra`. The code in the `my.app.worker` ns will only ever execute in the worker. Worker generation in `:dev` and `:release` mode.

TBD: `:dev` currently does not support reloading code in the worker while it is running. I suggest shutting down all workers using the `:devtools` `:before-load` function and restarting it in the `:after-load`.

# Production/Release Builds
 
By default the `:release` mode builds should just be a drop-in replacements for `:dev` mode builds. There should be no difference in the way you include them in your HTML. There are however a couple options you might want to use to allow caching of the generated output files.

## :module-hash-names

You can add `:module-hash-names true` to your build config which will automatically create a MD5 signature for each generated output module file. That means that a `:main` module will generate a `main.<md5hash>.js` instead of just the default `main.js`. This file can be cached forever since a file with different contents will have a new name.

This however means that including these files in your HTML gets a bit more complicated. For this purpose `shadow-devtools` generates a `manifest.json` in the configured `:public-dir`.

This file contains a JSON description of the module config together with an extra `"js-name"` property which maps the original module name to the hashed name. You can use this file in your server to figure out which files to include.

Some additional information is included but you should only need these:

```javascript
[{"name":"main", "js-name":"main.md5hash.js", "depends-on":[], ...}
 {"name":"extra", "js-name":"extra.md5hash.js", "depends-on":["main"], ...}]
```

I recommend using this `manifest.json` to configure the server side. `:dev` builds also produce this file and you may check this file for modifications to know when a new build completed. I use this file in production to know when a new CLJS release build should be loaded.

## :bundle-foreign

By default foreign includes (eg. CLJSJS packages) are included with each module, it will however be fairly common for your code to change more frequently than your dependencies. It is desireable to cache the foreign files for longer.

Adding `:bundle-foreign :separate` (defaults to `:inline`) to your build config will produce an additional file for each module that has foreign dependencies.

So you may get:

- `public-dir/main.js`
- `public-dir/extra-foreign-<md5hash>.js`
- `public-dir/extra.js`

The foreign files must be loaded before loading the actual module. When using the `:module-loader` this is done for you. Otherwise the `manifest.json` contains an extra `"foreign"` entry for each module which had foreign includes.



#### TBD:
- mention `shadow-util`?
