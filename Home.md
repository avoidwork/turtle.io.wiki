Welcome to the turtle.io wiki!

turtle.io is an easy to use web server for a node.js environment. Why have a complicated stack if you can have a super fast, async web server?

## Examples

### Virtual hosts

Virtual host keys are the hostname, and the value is the directory relative to "root".

```javascript
var turtle_io = require("turtle.io"),
    server    = new turtle_io(),
    params    = {};

params.debug  = true; // verbose console output
params.port   = 80;
params.root   = "/var/www";
params.vhosts = {
	"mysite.com"         : "mysite.com",
	"another-domain.com" : "another-domain.com"
}

server.start(params);
```

### Proxy routes

The /api route acts as a proxy to another service. This example also utilizes a `config.json` file local to the server script, for easy DevOps management.

```javascript
var config    = require("./config.json"),
    turtle_io = require("turtle.io"),
    server    = new turtle_io();

// Setting proxy routes
server.proxy(config.api, "/api");
server.proxy(config.api, "/api/[a-z]+");
server.proxy(config.api, "/api/[a-z]+/[a-z0-9]+");

server.start(config);
```

## Configuration
Configuration values can be set by editing `config.json` in the turtle.io directory, or by passing an Object to `start()`.

### debug
_Boolean (false)_

Determines if verbose log output to the console occurs.

### port
_Number (8000)_

Port the server will listen on.

### headers
_Object_

Response headers. CORS is enabled by default.

### index
_Array_

Files to look for when accessing a directory resource.

### cert
_Object_

SSL certificate

### key
_Object_

SSL certificate key/pem

### logs
_Object_

Logging configuration.

### root
_String (./sites)_

Relative path to the web root directory.

### vhosts
_Object_

Virtual hosts the server will respond for, `key` is the hostname & `value` is the directory relative to `root`.

### auth
_Object_

HTTP Authentication configuration, `key` is the hostname & `value` is the parameters. The following are valid:

* authRealm - Authentication realm.
* authFile - File where user details are stored in format {user:pass} or {user:passHash} for basic access and {user:realm:passHash} for digest access.
* authList - List where user details are stored in format {user:pass} or {user:passHash} for basic access and {user:realm:passHash} for digest access, ignored if authFile is specified.
* authType - Type of authentication, may be basic or digest, optional, default is basic.
* algorithm - Algorithm that will be used for authentication, may be MD5 or MD5-sess, optional, default is MD5. Only for digest authType.

## API

### all
Sets a route for all HTTP verbs

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
// Automatic RESTful handling of requests
server.all("/.*", server.request);

// or custom handling
server.all("/.*", function (res, req) {
	// Some logic that handles CRUD operations
	...

	// Respond to the Client
	server.respond(res, req, output[, status code, headers]);
});
```

### delete
Sets a DELETE route

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
server.delete("/.*", server.request);
```

### error
Error handler for requests

	@param  {Object} res Response Object
	@param  {Object} req Request Object
	@return {Object}     Instance

**Example**

```javascript
server.all("/.*", function (res, req) {
	something === true ? server.error(res, req) : server.request(res, req);
});
```

### get
Sets a GET route

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
server.get("/.*", server.request);
```

### hash
Creates a hash of `arg`

	@param  {Mixed}  arg     String or Buffer
	@param  {String} encrypt [Optional] Type of encryption (default is MD5)
	@param  {String} digest  [Optional] Type of digest (default is hex)
	@return {String}         Hash of arg

**Example**

```javascript
server.hash("hello world!");
```

### log
Logs a message

	@param  {Mixed}   msg     Error Object or String
	@param  {Boolean} error   [Optional] Write to error log (default: false)
	@param  {Boolean} display [Optional] Displays msgor on the console (default: true)
	@return {Object}          Instance

**Example**

```javascript
server.log("This will appear in the logs");
```

### post
Sets a POST route (create)

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
server.post("/.*", server.request);
```

### proxy
Proxies a request to a Server

	@param  {String} origin Host to proxy (e.g. http://hostname)
	@param  {String} route  Route to proxy
	@param  {String} host   [Optional] Hostname this route is for (default is all)
	@return {Object}        Instance

**Example**

```javascript
server.proxy("http://localhost:8001", "/api");
server.proxy("http://localhost:8001", "/api/[a-z]+");
```

### put
Sets a POST route (update)

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
server.put("/.*", server.request);
```

### request
Request handler which provides RESTful CRUD operations. Default route is for GET only.

	@param  {Object} req HTTP(S) request Object
	@param  {Object} res HTTP(S) response Object
	@return {Object}     Instance

**Example**

```javascript
server.request(req, res);
```

### respond
Echoes a response

	@param  {Object}  res             Response object
	@param  {Object}  req             Request object
	@param  {Mixed}   output          [Optional] Response
	@param  {Number}  status          [Optional] HTTP status code, default is 200
	@param  {Object}  responseHeaders [Optional] HTTP headers to decorate the response with
	@param  {Boolean} end             Signal the end of transmission, default is true
	@return {Objet}                   Instance

### restart
Restarts the server

	@return {Object} instance

**Example**

```javascript
server.restart();
```

### start
Starts the server

	@return {Object} Status

**Example**

```javascript
// Start with defaults, e.g. localhost:8000
server.start();

// or start with customization
server.start({port: 80, root: "/var/www"});
```
### status
Returns an Object describing the server status

	@return {Object} Status

**Example**

```javascript
server.status();
```

### stop
Stops the server

	@return {Object} Instance

**Example**

```javascript
server.stop();
```

### unset
Unsets a route

	@param  {String} route URI Route, accepts '*' as a wildcard
	@param  {String} verb  HTTP method
	@return {Object}       Instance

**Example**

```javascript
server.unset("/.*", "delete");
```

### write
Writes files to disk (POST & PUT)

	@param  {String} path  File path
	@param  {Object} res   HTTP response Object
	@param  {Object} req   HTTP request Object
	@return {Object}       Instance

**Example**

```javascript
server.put("/.*", function (res, req) {
	server.write(req.url, res, req);
});
```

## License
Copyright (c) 2012 Jason Mulligan  
Licensed under the BSD-3 license.