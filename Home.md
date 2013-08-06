Welcome to the turtle.io wiki!

turtle.io is an easy to use web server for a node.js environment. Why have a complicated stack if you can have a super fast, async web server?

[How it works](wiki/How-it-works)

#### Changes
- 0.6.1: Custom routes receive a third parameter of a Date instance. This should be passed as a sixth parameter to `this.respond` if DTrace probes are important to you!
- 0.10.0: The `req` & `res` parameters have reversed order in all APIs to be consistent with node.js and other projects.
- 0.11.0: LRU cache is introduced for Etag validation; size of cache is controlled by `cache` property.

## Examples

### Virtual hosts

Virtual host keys are the hostname, and the value is the directory relative to "root".

```javascript
var turtle = require("turtle.io"),
    config, server;

config = {
	default : "mycompany.com",
	ps      : 10,
	uid     : 100,
	port    : 80,
	root    : "/var/www",
	pages   : "custom",
	vhosts  : {
		"mycompany.com"      : "mycompany.com",
		"www.mycompany.com"  : "mycompany.com",
		"blog.mycompany.com" : "blog.mycompany.com"
	}
}

server = new turtle();
server.start(config);
```

### Proxy routes

The /api route acts as a proxy to another service. This example also utilizes a `config.json` file local to the server script, for easy DevOps management.

```javascript
var config    = require("./config.json"),
    turtle_io = require("turtle.io"),
    server    = new turtle_io();

// Setting proxy routes
server.proxy("https://api.github.com", "/github"[, "hostname"]);

server.start(config);
```

## Handling Uploads
The `request` object which is passed to every route handler as the second argument, will have a `body` property with the payload from the Client. It will not be coerced to another format, so if you expect JSON, you'll have to `JSON.parse()` it yourself (for now). This only applies to `PATCH`, `POST`, & `PUT` requests.

## Configuration
Configuration values can be set by editing `config.json` in the turtle.io directory, or by passing an Object to `start()`.

### auth
_Object_

[Optional] HTTP Authentication configuration, `key` is the hostname & `value` is the parameters. The following are valid:

* authRealm - Authentication realm.
* authFile - File where user details are stored in format {user:pass} or {user:passHash} for basic access and {user:realm:passHash} for digest access.
* authList - List where user details are stored in format {user:pass} or {user:passHash} for basic access and {user:realm:passHash} for digest access, ignored if authFile is specified.
* authType - Type of authentication, may be basic or digest, optional, default is basic.
* algorithm - Algorithm that will be used for authentication, may be MD5 or MD5-sess, optional, default is MD5. Only for digest authType.

### cache
_Number (1000)_

Size of LRU cache for Etag validation.

### cert
_Object_

[Optional] SSL certificate

### default
_String_

[Optional] Default hostname to handle requests which are not specified within _vhosts_; must be a valid entry within _vhosts_.

### headers
_Object_

Response headers. CORS is enabled by default.

### index
_Array_

Files to look for when accessing a directory resource.

### key
_Object_

[Optional] SSL certificate key/pem

### lag
_Number_

Milliseconds to configure `toobusy.maxLag()`, default is 70.

### logs
_Object_

Logging configuration.

### pages
_String (null)_

Directory relative to `root` which has files named for HTTP status codes, to be served upon error, e.g. `404.htm`.

### port
_Number (8000)_

Port the server will listen on.

### proxy
_Object_

Proxy configuration.

### proxy.rewrite
_Array_

Content-Type header values to apply URL rewrites to.

### ps
_Number (2)_

Number of worker processes to spawn (2), 1 queue & 1+ http.

### queue
_Object_

[Optional] Request queue settings.

* status - Boolean representing queue status URI availability (true)
* size - Batch size of queue processing (200)
* time - Milliseconds between queue processing (1000)
* handler - Queue processing function (null)

### root
_String (./sites)_

Relative path to the web root directory.

### session
_Object_

[Optional] Session configuration.

* id - Session cookie name (sid)
* salt - Salt for creating a cipher of the session id (turtleio) [recommended to change this] - reused by `server.cipher()`
* valid - Semantic representation of how long a session is valid ("15 minutes")
* gc - Milliseconds between garbage collection of expired sessions (60000)

### uid
_Number (null)_

[Optional] UID the workers should run as.

### vhosts
_Object_

Virtual hosts the server will respond for, `key` is the hostname & `value` is the directory relative to `root`.

## API

### all
Sets a route for all HTTP verbs

	@param  {RegExp}   route Route
	@param  {Function} fn    Handler
	@param  {Object}   timer Date instance
	@param  {String}   host  [Optional] Hostname this route is for (default is all)
	@return {Object}         Instance

**Example**

```javascript
// Automatic RESTful handling of requests
server.all("/.*", server.request);

// or custom handling
server.all("/.*", function (req, res, timer) {
	// Some logic that handles CRUD operations
	...

	// Respond to the Client
	server.respond(req, res, output[, status code, headers, timer]);
});
```

### allowed
Verifies a method is allowed on a URI

	@param  {String} method HTTP verb
	@param  {String} uri    URI to query
	@param  {String} host   Hostname
	@return {Boolean}       Boolean indicating if method is allowed

**Example**

```javascript
server.allowed("get", "/some/custom/path", "mydomain.com");
```

### allows
Determines which verbs are allowed against a URI

	@param  {String} url  URL to query
	@param  {String} host Hostname
	@return {String}      Allowed methods

**Example**

```javascript
server.allows("/some/custom/path", "mydomain.com"); // "GET", "HEAD", "OPTIONS", "POST", "PUT", "DELETE"
```

### cipher
Creates a cipher from two input parameters

	@param  {String}  arg    String to encrypt
	@param  {Boolean} encode [Optional] Encrypt or decrypt `arg` using `salt`, default is `true`
	@param  {String}  salt   [Optional] Salt for encryption
	@return {String}         Result of crypto operation

**Example**

```javascript
server.cipher("Hello World!");
```

### cookie.expire
Expires a cookie if it exists

	@param  {Object}  res    HTTP(S) response Object
	@param  {String}  name   Name of the cookie to expire
	@param  {String}  domain [Optional] Domain to set the cookie for
	@param  {Boolean} secure [Optional] Make the cookie only accessible via SSL
	@param  {String}  path   [Optional] Path the cookie is for
	@return {String}         Name of the expired cookie

**Example**

```javascript
server.cookie.expire(res, "myCookie", "mydomain.com");
```

### cookie.get
Gets a cookie from the request headers

	@param  {Object} req  HTTP(S) request Object
	@param  {String} name Name of the cookie to get
	@return {Mixed}       Cookie or undefined

**Example**

```javascript
var myCookieValue = server.cookie.get(req, "myCookie");
```

### cookie.list
Gets a list cookies from the request headers

	@param  {Object} req HTTP(S) request Object
	@return {Object}     Collection of cookies

**Example**

```javascript
var cookies = server.cookie.list(req);
```

### cookie.set
Sets a cookie in the response headers

	@param  {Object}  res    HTTP(S) response Object
	@param  {String}  name   Name of the cookie to create
	@param  {String}  value  Value to set
	@param  {String}  offset A positive or negative integer followed by "d", "h", "m" or "s"
	@param  {String}  domain [Optional] Domain to set the cookie for
	@param  {Boolean} secure [Optional] Make the cookie only accessible via SSL
	@param  {String}  path   [Optional] Path the cookie is for
	@return {Undefined}      undefined

**Example**

```javascript
server.cookie.set(res, "myCookie", "is awesome!", "7d", "mydomain.com");
```

### compressed
Pipes compressed asset to Client, or schedules the creation of the asset

	@param  {Object}  req     HTTP request Object
	@param  {Object}  res     HTTP response Object
	@param  {String}  etag    Etag header
	@param  {String}  arg     Response body
	@param  {Number}  code    Response status code
	@param  {Object}  headers HTTP headers
	@param  {Object}  timer   Date instance
	@param  {Boolean} local   [Optional] Indicates arg is a file path, default is false
	@return {Objet}          Instance

**Example**

```javascript
server.compressed(req, res, "abcdef", "Hello world!"[, timer]);
```

### compression
Determines what/if compression is supported for a request

	@param  {String} agent    User-Agent header value
	@param  {String} encoding Accept-Encoding header value
	@return {Mixed}           Supported compression or null

**Example**

```javascript
server.compression("Mozilla/5.0 (Macintosh; Intel Mac OS X 10_8_2) AppleWebKit/537.11 (KHTML, like Gecko) Chrome/23.0.1271.91 Safari/537.11", "gzip,deflate,sdch"); // gzip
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

	@param  {Object} res   Response Object
	@param  {Object} req   Request Object
	@param  {Object} timer Date instance
	@return {Object}       Instance

**Example**

```javascript
server.all("/.*", function (req, res, timer) {
	something === true ? server.error(req, res, timer) : server.request(req, res, timer);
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

### headers
Sets response headers

	@param  {Object}  req             HTTP(S) Request object
	@param  {Object}  res             HTTP(S) Response object
	@param  {Number}  status          [Optional] HTTP status code, default is 200
	@param  {Object}  responseHeaders [Optional] HTTP headers to decorate the response with

**Example**

```javascript
server.headers(req, res, 200, {"Content-Length": 1234, "Content-Type": "application/json"});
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

### queue
Queues a request for processing

	@param  {Object}   req      HTTP(S) request Object
	@param  {Object}   res      HTTP(S) response Object
	@param  {Function} callback Callback function to execute when processed
	@param  {String}   id       [Optional] Queue item ID
	@param  {Object}   headers  [Optional] HTTP headers to decorate the response with
	@param  {Object}   timer    [Optional] Date instance
	@return {Object}            Instance

**Example**

```javascript
server.post("/tokens", function (req, res, timer) {
	server.queue(req, res, function () {
		...
	}, undefined, {Allow: "GET, POST"}, timer);
});
```

### redirect
Sets a temporary or permanent redirection for a route

	@param  {String}  route     Route to redirect
	@param  {String}  url       URL to redirect the Client to
	@param  {String}  host      [Optional] Hostname this route is for (default is all)
	@param  {Boolean} permanent [Optional] `true` will indicate the redirection is permanent
	@return {Object}            instance

**Example**

```javascript
server.redirect("/.*", "http://signup.ottawa.io", "ottawa.io");
```

### request
Request handler which provides RESTful CRUD operations. Default route is for GET only.

	@param  {Object} req   HTTP(S) request Object
	@param  {Object} res   HTTP(S) response Object
	@param  {Object} timer Date instance
	@return {Object}       Instance

**Example**

```javascript
server.request(req, res, timer);
```

### respond
Echoes a response

	@param  {Object}  req             HTTP(S) request Object
	@param  {Object}  res             HTTP(S) response Object
	@param  {Mixed}   output          [Optional] Response
	@param  {Number}  status          [Optional] HTTP status code, default is 200
	@param  {Object}  responseHeaders [Optional] HTTP headers to decorate the response with
	@param  {Object}  timer           [Optional] Date instance, if not supplied 0 will appear erroneously
	@param  {Boolean} end             [Optional] Enable compression of the response (if supported)
	@return {Objet}                   Instance

**Example**

```javascript
server.respond(req, res, output[, status code, headers, timer]);
```

### restart
Restarts the server

	@return {Object} instance

**Example**

```javascript
server.restart();
```

### routes
Retrieves routes

	@param  {String} method [Optional] HTTP method/verb
	@param  {String} host   [Optional] Host to lookup, defaults to `all`
	@return {Object}        Hash of routes

**Example**

```javascript
var routes = server.routes();
```

### session.create
Creates a session

	@param  {Object} req HTTP(S) request Object
	@param  {Object} res HTTP(S) response Object
	@return {Object}     Session

**Example**

```javascript
var session = server.session.create(req, res);
```

### session.destroy
Destroys a session

	@param  {Object} req HTTP(S) request Object
	@param  {Object} res HTTP(S) response Object
	@return {Object}     Instance

**Example**

```javascript
server.session.destroy(req, res);
```

### start
Starts the server

	@param  {Object}   args Parameters to set
	@param  {Function} fn   [Optional] Error handler
	@return {Object}        Instance

**Example**

```javascript
// Start with defaults, e.g. localhost:8000
server.start();

// or start with customization
server.start({port: 80, root: "/var/www"});

// or start with customization & error handling
server.start({port: 80, root: "/var/www"}, function (req, res) {
	server.respond(req, res, "custom error", 500);
});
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

### url
Concatinates the request URL

	@param  {Object} req HTTP(S) request Object
	@return {String}     Complete request URL

**Example**

```javascript
var url = server.url(req);
```

### write
Writes files to disk (POST & PUT)

	@param  {String} path  File path
	@param  {Object} req   HTTP(S) request Object
	@param  {Object} res   HTTP(S) response Object
	@param  {Object} timer Date instance
	@return {Object}       Instance

**Example**

```javascript
server.put("/.*", function (req, res, timer) {
	server.write(req.url, req, res, timer);
});
```

## License
Copyright (c) 2013 Jason Mulligan  
Licensed under the BSD-3 license.