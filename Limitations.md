## Global variables injected by reporters are not fully supported

*Description*: if the reporter injects its own global variable into the process it is not fully supported. Let's take [mocha-allure-reporter](https://www.npmjs.com/package/mocha-allure-reporter) as an example. It injects `global.allure` variable which is an instance of `allure-js-commons` runtime. While this works as expected for `mocha` when it runs one process, this becomes tricky for `mocha-parallel-tests`.

The problem is related to the multi-process behaviour. In `mocha-parallel-tests` reporter instance is created in the master (aka "main") process. It's not created for each of the forked processes which execute the test files. Instead, these processes are using its own reporter which primary task is to provide the test results back to the main process, where these results get merged with the results from other processes.

You could've argued that we can run the tests with a custom reporter in both main and forked processes. We can do this. The issue, however, is that the global variable injected by this custom reporter is different for main and subprocess, e.g. you likely get wrong or misinterpreted result.

*Outcome*: do not use global variables injected by custom reporters or use `mocha` to run your tests.