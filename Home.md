Welcome to the HelloKarma wiki!

Setting proxy for npm

**To get proxy set in npm**
`npm config get proxy`

**To set proxy with npm**

`npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080`

Reference : http://jjasonclark.com/how-to-setup-node-behind-web-proxy/

**How to remove npm proxy**

`npm config rm proxy`
`npm config rm https-proxy`

Reference : http://jonathanblog2000.blogspot.sg/2013/11/set-and-reset-proxy-for-git-and-npm.html

Installing karma with jasmine and angular

**Install AngularJS**

`npm install angular --save`

**Install Karma**

`npm install -g karma --save-dev`

**Install Jasmine**

`npm install karma-jasmine jasmine-core --save-dev`

##Install ngMock##

ngMock allows you to inject and mock angular services to help you test your application.

`npm install angular-mocks --save-dev`

##Browsers##

Install browser launcher on which you want karma to run your tests. We need to install atleast one browser. I’ll use Chrome.

`npm install karma-chrome-launcher --save-dev`

##Create two folders in  your working directory.##

`mkdir app //your script files, controllers,filters etc.
mkdir tests //here we will keep our tests.`
 
##karma.conf.js##

`karma init`

Select Jasmine as your testing framework.
Select browser, I’ve selected Chome.
Specify the paths to your js and spec files. Eg. 'app/*.js', 'test/*.js‘.
After answering a few more questions you should be done.
Open up your karama.conf.js and add the location of angular.js in to the files array.
node_modules/angular/angular.js
Add the location for ngMock just below that.
node_modules/angular-mocks/angular-mocks.js

##Starting karma##

`karma start`