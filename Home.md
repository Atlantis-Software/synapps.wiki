# Synapps

## Getting started

### Installing

Assuming you’ve already installed [Node.js](https://nodejs.org/en/), create a directory to hold your application, and make that your working directory.

```bash
$ mkdir myapp
$ cd myapp
```

Use the npm init command to create a package.json file for your application. For more information on how package.json works, see Specifics of npm’s package.json handling.

```bash
$ npm init
```

This command prompts you for a number of things, such as the name and version of your application. For now, you can simply hit RETURN to accept the defaults for most of them, with the following exception:

```bash
entry point: (index.js)
```

Enter app.js, or whatever you want the name of the main file to be. If you want it to be index.js, hit RETURN to accept the suggested default file name.

Now install Synapps in the myapp directory and save it in the dependencies list. For example:

```bash
$ npm install @synapps/core --save
```

To install Synapps temporarily and not add it to the dependencies list:

```bash
$ npm install @synapps/core --no-save
```

By default with version npm 5.0+ npm install adds the module to the dependencies list in the package.json file; with earlier versions of npm, you must specify the --save option explicitly. Then, afterwards, running npm install in the app directory will automatically install modules in the dependencies list.


### Hello world
Embedded below is essentially the simplest Synapps app you can create. It is a single file app.

```js
var synapps = require('@synapps/core');
var app = synapps();

app.route('helloworld', [{}, function(req) {
  req.resolve('hello world');
}]);

app.listen(3000);
```

This app starts a server and listens on port 3000 for connections. The app responds with “Hello World!” for requests to the URL (/API/helloworld). For every other path, it will respond with a 404 Not Found.

First create a directory named myapp, change to it and run npm init. Then install express as a dependency, as per the installation guide.

In the myapp directory, create a file named app.js and copy in the code from the example above.

Run the app with the following command:

$ node app.js

Then, load http://localhost:3000/API/helloworld in a browser to see the output.


### Basic routing


