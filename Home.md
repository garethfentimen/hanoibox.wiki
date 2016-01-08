Welcome to the hanoibox wiki!

I will attempt to keep track of the architectural decisions here.

Server-side: NodeJS using the ExpressJS framework, NPM package manager.

Client-side: AngularJS 1.x, JSPM package manager including the use of systemJS. This means that all scripts are automatically transpiled when working on them locally. A build package must be produced before deploying.

Both client-side and server-side are transpiled to ES5 from JavaScript2015 using Babel.

Client side JS Unit testing with Jasmine using the Karma Test-Runner. Server side is purely headless Jasmine.

https://mongolab.com/login/

http://hanoibox.azurewebsites.net/sysadmin/