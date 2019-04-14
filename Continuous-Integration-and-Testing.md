## CI Server

[![Build Status](https://travis-ci.com/luishowell/infotainment-system.svg?branch=master)](https://travis-ci.com/luishowell/infotainment-system)

To ensure merges with the master branch do not break the build, a [Travis CI](https://travis-ci.org/) server is used. When any change is pushed to the master branch, the Travis server will attempt to build it and then run the unit tests. If either of these actions fails, an email notification will be sent out, allowing the issue to be rectified quickly. In addition to testing code updates, the Travis server will also update the [Doxygen documentation](https://luishowell.github.io/infotainment-system/annotated.html) on Github pages whenever a change is made.

## Unit Tests
