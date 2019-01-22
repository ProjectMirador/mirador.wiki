## Running the test suite
All tests are run from the root directory of the project.
```sh
$ npm test # an alias of npm run test
```

Running the test suite not headless.

```sh
$ HEADLESS=false npm test
```

Watching files and then rerunning tests

```sh
$ npm run test:watch # note you need to provide "run"
```

Running a specific test

```sh
$ npm test componentPlugins # will match tests to "componentPlugins" argument
```

Also works with `test:watch`

```sh
$ npm run test:watch componentPlugins
```