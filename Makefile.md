Other makefile than the one at the root of the engine, only have **make** and **make clean**, which builds the .cpp files into .o and creates an executable at the bin directory of the "subproject".

## Commands of _gs2d\_engine/makefile_ (root)

### Engine

| Command        | Description                                                                               |
| -------------- | ----------------------------------------------------------------------------------------- |
| **make**       | Builds the engine into .o objects in _gs2d/bin_ and into .a static library at _gs2d/lib_. |
| **make clean** | Removes the .o objects and the .a created by **make**.                                    |

### Coverage

| Command                | Description                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **make coverage**      | Builds the engine into .o and .gcno in _coverage/bin_ and into .a static library at _coverage/lib_.               |
| **make cleancoverage** | Removes the .o, .gcno objects and .a created by **make coverage**. Also removes any .gcda file at _coverage/bin_. |

### Tests

> Note: For **make tests** to work, you must have run **make coverage**.

| Command             | Description                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **make tests**      | Builds the tests into .o objects and create an executable, in _gs2d/bin/test_. For this to work, you need to run **make coverage** first. |
| **make cleantests** | Removes the .o objects and the executable created by **make tests**.                                                                      |

### Coverage report

> Note: For **make creport** to work, you must have run **make tests** and have executed them. If the build fails, the _coverage/report_ directory will still be created, and "make: Nothing to be done for 'creport'." may occur. If that happens, run **make cleancreport** and try again.

| Command               | Description                                                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **make creport**      | Calls **lcov** to create the file _coverage/lcov.info_ and calls **genhtml** to generate the HTML report from the .info, in _covarage/report_. |
| **make cleancreport** | Removes the .info file and the _coverage/report_ directory.                                                                                    |

### Clean everything

| Command              | Description                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **clean everything** | Same result as running **make clean**, **make cleancoverage**, **make cleantests** and **make cleancreport**. |

