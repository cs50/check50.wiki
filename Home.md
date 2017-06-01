
# This is check50.

## Structure

Each check file (e.g. `problem.py`) will consist of a class `Problem` which descends from `Test` which descends from `unittest2.TestCase`.

- Each check file will consist of one or more checks, each of which is a method with decorator `@check` which may optionally take arguments.
- If arguments are passed into the check, each argument is the name of a function representing a "dependency" check, i.e. if any of the dependency checks failed (or have not yet run), then the current check should be "skipped" (and we'll need to build into the test object some notion of how to indicate a skipped test).
- The decorator should also (outside of any functions) append to a class variable a list of all of the function check names. This way, the `test_suite()` function can access the list of function names and determine which checks to run. We can get the name of the current method being run by a `TestCase` descendent via `self._testMethodName`
- The decorator should also override the `assert()` method in such a way that if the assertion is false, that gets logged in a class dictionary of some sort so that future checks know that a previous check failed.
- The decorator should also wrap the test function in such a way that if the test function completes without any failures, that gets logged in the same class dictionary so that future checks know that a previous check succeeded.