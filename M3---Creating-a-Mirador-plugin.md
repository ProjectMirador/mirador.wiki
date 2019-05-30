You can use `nwb` to quickly scaffold a Mirador 3 plugin.

```bash
$ npm i -g nwb
```

```bash
$ nwb new react-component mirador-share-plugin
Creating a react-component project...
? Do you want to create an ES modules build for use by compatible bundlers? Yes
? Do you want to create a UMD build for global usage via <script> tag? Yes
? Which global variable should the UMD build set? MiradorShare
  create .gitignore
  create .travis.yml
  create CONTRIBUTING.md
  create README.md
  create demo/src/index.js
  create nwb.config.js
  create package.json
  create src/index.js
  create tests/.eslintrc
  create tests/index-test.js
✔ Installing react and react-dom
✔ Initing Git repo
```

Add mirador as a dev dependency

```sh
$ npm i --save-dev mirador@alpha
```

Make sure that `mirador`, `react` and `react-dom` are peer dependencies.

```diff
  "peerDependencies": {
+    "mirador": "^3.0.0-alpha.7",
-    "react": "16.x"
+    "react": "16.x",
+    "react-dom": "16.x"
  },
  "devDependencies": {
+    "mirador": "^3.0.0-alpha.7",
    "nwb": "0.23.x",

```

Install dependencies

```sh
$ npm install
```
