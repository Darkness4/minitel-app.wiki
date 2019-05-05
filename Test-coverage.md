## How to view test coverage

The easiest way to see our overall test coverage should be using the [Minitel page on Coveralls](https://coveralls.io/github/Darkness4/minitel-app). The graph at the top is supposed to be updated with green commit to the master branch. Unfortunately Coveralls has been broken for Flutter for a long time and no progress has been made to resolve [the issue](https://github.com/lemurheavy/coveralls-public/issues/1103).

IDEs typically have ways to show this information. For example, here is how to show it in Atom:

1. Install the [lcov-info](https://atom.io/packages/lcov-info) package.  This package has a few quirks to its UI, but it generally seems to work.

2. Open `minitel-app` in Atom.  The lcov-info plugin only seems to work if you open `minitel-app` directly (as opposed to opening one of its parent directories).

3. Open a `dart` file in the `lib/src` directory.  For some reason, you need to have a Dart file open in order to activate the lcov-info plugin.

4. Activate the lcov-info package using the `Packages > Lcov Info > Toggle` menu command.

5. At this point, you should see green and red highlighted lines in `dart` files (hopefully more green than red) as well as a scrollable list of the coverage percentages for each file in `package:flutter`.  The green lines mean this line was executed in a test.  The red line means that this line is a candidate for execution but was not executed in a test. Lines that are highlighted are not considered candidates for execution. Some of the non-highlighted lines are a bit surprising (e.g., return statements or constant declarations), but they appear to be correct.

If you use Emacs, you can use the `coverlay` package. Use `coverlay-load-file` to specify the `.../minitel-app/coverage/lcov.info` file, configure `coverlay:base-path` to point to the `.../minitel-app`, and configure other aspects of the `coverlay` package as you desire.

## How compute test coverage

If you want to recompute coverage data from scratch, you can use the `--coverage` flag.  For example, `cd minitel-app && flutter test --coverage`.