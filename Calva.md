(Only tested with `browser` targets so far. Probably works with other targets too.)

Since Calva uses nRepl and Cider you need to include this dependency in `shadow-cljs.edn`:

```[cider/cider-nrepl "0.22.1"]```

`shadow-cljs` will inject the required `cider-nrepl` middleware once it sees this dependency.

Once that is done start your shadow app. (Using whatever build instead of `app`.):

```$ shadow-cljs watch app```

Once the app is loaded in the browser, and you see `JS runime connected` in the terminal where you started the app, Calva can connect to its repl. Open the project in VS Code and Calva will by default try to auto connect and prompt you with a list of builds read from `shadow-cljs.edn`. Select the right one (`:app` in this example) and Calva's Clojure and Clojurescript support is activated.

(If you already have the project open in VS Code when you start the app, issue the `clojure4vscode: connect` command.)

Some of the things you can now do:

**Intellisence and stuff:**

- Peek at definitions on hover.
- Get auto completion help.
- Navigate to definitions (`cmd-click` on Mac, might be `ctrl-click` on Windows and Linux).

**Evaluation of the file, forms and selection:**

- Evaluate the file: `ctrl+alt+v enter` (This is done automatically one opening files.)
- Evaluate inline: `ctrl+alt+v e`
- Evaluate and replace them in the editor: `ctrl+alt+v r`
- Pretty print evaluation resuls: `ctrl+alt+v p`
- Send forms to the integrated terminal repls for evaluation: `ctrl+alt+v alt+e`

**Run tests**

- Run namespace tests: `ctrl+alt+v t`
- Run all tests: `ctrl+alt+v shift+t` (Really clunky in large projects so far.)
- Rerun previously failing tests: `ctrl+alt+v ctrl+t`
- Test failures are marked in the explorer and editors and listed in the Problem tab for easy access.

**Terminal repls**:

- Show repl terminal: `ctrl+alt+v z`
- Switch namespace in terminal repl to that of the currently open file: `ctrl+alt+v n`
- Load current file and switch namespace in: `ctrl+alt+v alt+n`

**Cljc files**

- Switch between Clojure and Clojurescript repl `ctrl+alt+v alt+c`. (Determines both which repl is backing the editor and what terminal repl is being accessed, see above.)
