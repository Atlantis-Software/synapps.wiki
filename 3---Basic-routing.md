Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path)

Route definition takes the following structure:

```js
app.route(PATH, [PARAMS, HANDLER]);
```

Where:
* app is an instance of synapps.
* PATH is a path on the server.
* PARAMS is an object that define parameters for this route.
* HANDLER is the function executed when the route is matched.

> This tutorial assumes that an instance of synapps named app is created and the server is running. If you are not familiar with creating an app and starting it, see the [[Hello world|2---Hello-world]] example.

The following example illustrate defining a simple route.
Respond with Hello World! on the url /API/helloworld :

```js
app.route('helloworld', [{}, function(req) {
  req.resolve('Hello World!');
}]);
```
### Route paths

all paths defined by route method respond suburl 

### Route parameters

### Route handler

### Req methods