## Running the test suite
All tests are run from the root directory of the project.
```sh
$ npm test # an alias of npm run test
```

Running the test suite headless.

```sh
$ CI=true npm test
```

Watching files and then rerunning tests

```sh
$ npm run test:watch # note you need to provide "run"
```

Running a specific test

```sh
$ CI=true npm test componentPlugins # will match tests to "componentPlugins" argument
```

Also works with `test:watch`

```sh
$ CI=true npm run test:watch componentPlugins
```