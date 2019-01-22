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

### Using the debugger in tests
You can use the debugger built into node when running the tests.  Begin by placing `debugger` statements anywhere in code or tests that you would like to have console/debug access to.

Now run the tests under the node debugger:

```sh
$ node --inspect-brk node_modules/.bin/jest --runInBand --c jest.json
```
Now go to `chrome://inspect` and click on the `inspect` link under `Remote Target` (which should be a localhost link).

The debugger is at the first line of the jest test harness itself. You can begin the test suite by pressing "Play"/"Resume" button in the console debugger.

See Jest's [documentation](https://jestjs.io/docs/en/troubleshooting) for more info
