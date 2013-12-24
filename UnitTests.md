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

## Using Google Test

The API uses macros for most things.

Include the library:

    #include "gtest/gtest.h"

Declare a test like this:

    TEST (TestSuiteName, testName)
    {
      // Operations and assertions in here
    }

Within a test you can specify _assertions_ and _expectations_. The difference is that, when running, an unmet assertion will halt execution of the test, whereas an unmet expectation will be logged and the test will continue. Both have their uses.

Custom messages may be provided for failures via the `<<` stream operator.

    EXPECT_TRUE ( foo.isActive() ) << "Should be active";
    ASSERT_FALSE ( bar.isOverloaded() );

    EXPECT_EQ ( 2, goalObservations.size() ) << "Should be exactly 2 goal observations";
    EXPECT_NE ( 0, joints.size() ) << "Must have a joint";

    EXPECT_GT ( lines.size(), 1 ) << "Should be more than one line";
    EXPECT_LT ( lines.size(), 5 ) << "Should be fewer than 5 lines";

    FAIL() << "Should not reach this point";
    SUCCEED() << "Test is complete";

More information is available at these links:

* https://code.google.com/p/googletest/wiki/Primer
* https://code.google.com/p/googletest/wiki/AdvancedGuide