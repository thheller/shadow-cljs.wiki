Creating production/release versions of your builds is covered by the `--release` mode flag in the `shadow-cljs` CLI tool. It takes the same configuration that you are using during development but applies a few extra settings and runs the code through the Closure Compiler.

You'll usually end up with one file but some `:target` presets use `:modules` to allow you to split your code into smaller JS files that you can load on demand. Since that will be the most common for `:browser` I'll use that as an example.

### Configuration

```clojure
;; shadow-cljs.edn configuration
{:source-paths ["src"]
 :dependencies []
 :server {:autostart #{:app}}
 :builds
 {:app
  {:target :browser
   :output-dir "public/js"
   :asset-path "/js"
   :modules {:common {:entries [my.app.common]}

             :page-a {:entries [my.app.page-a]
                      :depends-on #{:common}}

             :page-b {:entries [my.app.page-b]
                      :depends-on #{:common}}}
   }}}

```

### Development

During development you compile this build via 
```
shadow-cljs --build app --once # (or --dev)
```

During development this produces the files in the `public/js` directory with a `.js` file per `:module`.

```
public
└── js
    ├── cljs-runtime (lots of .js files omitted)
    ├── common.js
    ├── manifest.json
    ├── page-a.js
    └── page-b.js
```

### Creating a Release

Taking that build to production only requires running

```
shadow-cljs --build app --release
```

It will produce the same files but this time they are optimized by the Closure Compiler and the `cljs-runtime` directory is no longer required. So you only need the three `.js` files. `manifest.json` contains some useful information about your build that other tools can use but for now it is safe to ignore.

### Release-only Configuration

`shadow-cljs` lets you override certain settings for release mode. Most of your config will usually be the same as in development but you can override each option easily by specifying a nested `:release` map.

Suppose you want to put your release files into a different directory. You can do that by adjusting the config like this

```clojure
;; shadow-cljs.edn configuration
{:source-paths ["src"]
 :dependencies []
 :server {:autostart #{:app}}
 :builds
 {:app
  {:target :browser
   :output-dir "public/js"
   :asset-path "/js"
   :modules {:common {:entries [my.app.common]}

             :page-a {:entries [my.app.page-a]
                      :depends-on #{:common}}

             :page-b {:entries [my.app.page-b]
                      :depends-on #{:common}}}
;; ---- this is new ---
   :release
   {:output-dir "production/js"}
;; --------------------
   }}}
```

The `:release` map will be merged into the config when using `--release` only and each key will override the default value. The same can be done for `:dev` if you prefer.

# Closure Compiler

Since release builds by default run through `:advanced` compilation by the Closure Compiler there may be a few things that we need to take care of.

The `--check` command compiles your files in `:release` mode but only runs the code through the Closure Compiler checks. Its a quick way to discover missing externs.

```
shadow-cljs --build app --check
``` 

If you get no warnings you are done.

## Externs

TBD

```clojure
;; shadow-cljs.edn configuration
{:source-paths ["src"]
 :dependencies []
 :server {:autostart #{:app}}

 :builds
 {:app
  {:target :browser
   :output-dir "public/js"
   :asset-path "/js"
   :modules {:common {:entries [my.app.common]}

             :page-a {:entries [my.app.page-a]
                      :depends-on #{:common}}

             :page-b {:entries [my.app.page-b]
                      :depends-on #{:common}}}

   :release
   {:output-dir "production/js"}

;; --- this is new ---
   :compiler-options
   {:externs ["my-externs.js"]}
;; -------------------
   }}}

```