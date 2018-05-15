# Overview
Policies functions are functions for authorization and access control. they let you execute some logic before a route is run, to determine whether or not to continue processing the request. The most common use-case for policies is to restrict certain routes to logged-in users only.

# Sample
```
var synapps = require('@synapps/core');
var app = synapps();

app.policy('myPolicy', function(req, next) {
  var check = true;
  // do some check
  if (check) {
    // policy passed
    return next();
  }
  // policy refuse this request
  next('forbiden');
});

app.route('/', {
    policy: 'myPolicy'
  }, function(req) {
    req.resolve('OK');
});
```