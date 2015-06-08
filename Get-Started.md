## Prerequisites 

**1. Download and install [Git](http://git-scm.com)**

**2. Tell git to use https instead of git protocol**

Many corporate firewalls blocks the git protocol, causing tools like bower to fail without jumping through some hoops.The solution is to tell git to always use https instead of git by running the following command:

`git config --global url."https://".insteadOf git://`

**3. Download and install [Iojs](https://iojs.org/fr/)  or [NodeJS](https://nodejs.org/)**

**4. Install [Grunt](http://gruntjs.com/).** 

To do this run your command shell as Administrator(for Windows):
  
`npm install -g grunt-cli`

**5.Install [Bower](http://bower.io/).**

To do this run your command shell as Administrator(for Windows):

`npm install -g bower`

**6.Install [Less](http://lesscss.org/).**

`npm install -g less`
## Retrieve the source code from SVN

To retrieve the source code from SVN, you need to have a client for SVN installed. 
Check out from `https://sermilsvn.salviadev.local/svn/Master/LOAN_IMMO/trunk/WebApp/phoenix`.
Make a copy of the folder `phoenix-seed` :  `my-application`


## Install third-party libraries

Go in the folder `my-application` and run the following commands.

```
  npm install
  bower install
```

## Configiure proxy

`/server/proxy.js`

## Stat the application server

Go in the folder `my-application` and run the following command:

```
  grunt
```
In your prefered browser go to the address `http://localhost:9999/#/home`



[Back to wiki] (./Phoenix-SMS)