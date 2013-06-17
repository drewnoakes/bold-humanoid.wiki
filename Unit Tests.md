We have created a suite of unit tests using the [Google Test](https://code.google.com/p/googletest/) framework.

They may be found in the `test` folder.

Tests are run as part of the cmake build.

Alternatively you may run the `test/unittests` executable directly.

Be aware that tests that pass on one computer may fail on another computer (such as the robot.)

## Command Line Options

The `unittests` executable supports various command line options.

To list all available tests:

    ./unittests --gtest_list_tests

To run only the `MathTests`:

    ./unittests --gtest_filter=MathTests*

To run only the `lerp` test from `MathTests`:

    ./unittests --gtest_filter=MathTests.lerp