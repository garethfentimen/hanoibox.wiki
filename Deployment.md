Please note: The act of merging the develop branch into master will cause the production site to be updated!

Before merging a stable develop branch into master please do the following:

+ Run test.ps1 and testFrontEnd.ps1 confirming that all unit tests are passing - (should automate)
+ Run build-server.ps1. This uses Babel to convert the modern JS code to ES5 code. The result is found in the build directory. (This sucks - should do something to fix this)
+ Run the JSPM bundle-sfx tool. This is done by running the build.ps1 file in the public area.
+ Run the JSPM bundle-sfx tool. This is done by running the build.ps1 file in the sysadmin area.
+ Run gulp css and gulp fonts depending on whether these have changed.
+ Start up the site in production mode using `npm run startProd`

Fingers crossed! If it goes wrong this KUDU diagnostic screen is the best: https://hanoibox.scm.azurewebsites.net

Try Tools -> Diagnostic Dump