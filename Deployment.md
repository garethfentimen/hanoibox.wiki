The act of merging the develop branch into master will cause the production site to be updated!
Before merging a stable develop branch into master please do the following:

1) Run test.ps1 confirming that all unit tests are passing - (should automate)
2) Run build-server.ps1. This uses Babel to convert the modern JS code to ES5 code. The result is found in the build directory. (This sucks - should do something to fix this)
3) Run the JSPM bundle-sfx tool. This is done by running the build.ps1 file in the public area.
4) Run the JSPM bundle-sfx tool. This is done by running the build.ps1 file in the sysadmin area.
5) Run gulp css and gulp fonts depending on whether these have changed.

Fingers crossed!