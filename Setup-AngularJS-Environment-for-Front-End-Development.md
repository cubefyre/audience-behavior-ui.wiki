We will use various JS frameworks to automate the development, testing and deployment. This blog covers setting up AngularJS dev environment for Mac. 

Review the following blog post to get an understanding of various JS frameworks required to build scalable web-apps Generating a bare bones AngularJS app with Yeoman (http://yeoman.io/learning/index.html)

I will also encourage you to go through this 10-step tutorial, it will bring you up-to-speed quickly : http://yeoman.io/codelab/meet-yeoman.html 

The generator-angular guide is here:  [https://github.com/yeoman/generator-angular#readme ](https://github.com/yeoman/generator-angular#readme )

**Key Concepts**
* Yeoman is used to generate the scaffolding of your app for you. It’ll create the basic folders, files and configurations to get you up and running quickly.
* Grunt is used to speed up development and help perform repetitive tasks
* Bower is used to add third party plugins/frameworks and resolve dependencies: 

Bower is a package manager. It will help us to quickly find and install our favorite CSS frameworks, javascript libraries and plugins with just a few simple commands.

**Following softwares are required:**
_node.js, Yeoman, Grunt, Bower, AngularJS, Bootstrap_

Remove node JS from your machine if you already installed to move forward with a clean installation
```
sudo npm uninstall npm -g
sudo rm -rf /usr/local/lib/node
sudo rm -rf /usr/local/lib/node_modules
sudo rm -rf /var/db/receipts/org.nodejs.*
sudo rm -rf /usr/local/include/node
sudo rm -rf ~/.npm
sudo rm -rf ~/.node-gyp
sudo rm /opt/local/include/node 
sudo rm /usr/local/bin/node
sudo rm /usr/local/bin/npm
sudo rm /usr/local/share/man/man1/node.1
sudo rm /usr/local/lib/dtrace/node.d
sudo rm -rf ~/.npm
sudo rm -rf ~/.node-gyp
sudo rm /opt/local/bin/node
sudo rm -rf /opt/local/lib/node_modules
```

Download the latest version of node.js from http://nodejs.org/ and follow the instructions to install node and NPM

**Install yo, grunt-cli and bower globally for all users on your machine**
```
sudo npm install -g yo grunt-cli bower
```

**we need generators for yomN, run the following to install the AngularJS and Karma generator**
```
sudo npm install -g generator-angular generator-karma
sudo npm install -g generator-angular generator-karma
```

If you run into permission / access issues, which you will when installing packages at global level, I suggest running this command:

```
sudo chown -R `whoami` ~/.npm
```

To generate a AngularJS application, in a fresh project directory, run:
```
yo angular
```
 
Yeoman kindly used bower to install Bootstrap for us earlier, but that was just the Bootstrap CSS. We want all the nifty Javascript widgets as well. Since we’re building an AngularJS app, we’ll need Bootstrap javascript that works with Angular. The –save flag tells bower to add this to our bower.json file as a dependency
```
bower install angular-bootstrap --save
```

Choose the right version of angular js and you are ready to start the development using AngularJS

Go through the .bowerrc setup - this is the content of my file
```
{
"directory": "bower_components",
"json": "bower.json"
}
```

Check out your newly generated app by running following command
```
grunt serve
```

For the test framework, install following packages before continuing with testing
```
npm install grunt-karma karma-phantomjs-launcher karma-jasmine --save-dev
```

Run  following command to start test
```
grunt test
```

Now you can get started with building AngularJS app. 