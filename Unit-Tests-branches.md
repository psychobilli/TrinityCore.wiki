For the unit tests to work, you must download GoogleTest from https://github.com/google/googletest.  Save this repository anywhere on your computer, then create an environment variable called "GTEST_ROOT" and set the path to the top folder for the project (i.e. C:/GoogleTest).  After configuring in CMake and generating a project from the unit test branch, you should see gmock, gmock_main, gtest and gtest_main projects added to the solution.

Also, the libmysql.dll and libeay32.dll will need to be copied to the RelWithDebInfo folder under ../_build_/bin/.

For some unit tests to work, the dbc, maps and mmaps (and vmaps if you have them) must be moved to the RelWithDebInfo folder to.  I may figure out how to move those out of there some day.