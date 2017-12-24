the following was just from https://github.com/thheller/shadow-cljs/issues/57#issuecomment-346464244 

----

Running tests from the CLI might not be the best option since tests may need a bunch of config to be properly setup. Instead I added the basic outline how browser tests could look.

In shadow-cljs.edn:

```clj
{:builds
 {:my-tests
  {:target :browser-test
   :test-dir "out/demo-test-dummy"
   :devtools
   {:http-port 8606
    :http-root "out/demo-test-dummy"}}}
```

Then: 

```
shadow-cljs watch my-tests
open http://localhost:8606
```

`watch` takes care of live-reloading and REPL. By default all namespaces are included that match the default `:ns-regexp "-test$"` pattern. The default `:runner-ns shadow.test.browser` is used but you can define your own as long as you define the same `init`, `start`, `stop` functions.

To do all of this I "hacked" `cljs.test` and made it register all tests at runtime. Previously everything had to be built on top of macros since only they could access the analyzer data and find the required vars.

Instead there is now a `shadow.test/tests-ref` atom which keeps references to all tests vars.

I think we can build better UIs for this but its a start.

![](https://user-images.githubusercontent.com/144930/33148283-878aee52-cfcb-11e7-8c8d-2ef50540b2ad.png)