Welcome to the turtle.io wiki!

turtle.io is an easy to use web server for a node.js environment. Why have a complicated stack if you can have a super fast, async web server?

[How it works](wiki/How-it-works)

#### Changes
- 0.6.1: Custom routes receive a third parameter of a Date instance. This should be passed as a sixth parameter to `this.respond` if DTrace probes are important to you!
- 0.10.0: The `req` & `res` parameters have reversed order in all APIs to be consistent with node.js and other projects.
- 0.11.0: LRU cache is introduced for Etag validation; size of cache is controlled by `cache` property.
- 0.12.0: Rewrote most of the app, changing the API. Dtrace probes & clustering are gone.
- 0.12.29: Changed order of parameters for `this.proxy()`
- 1.1.0: Deprecated `this.cipher()`, fixed `this.respond()` & `this.session{}`
- 1.1.4: Added `logs.syslog` boolean to configuration flags, to disable emitting to syslog
- 1.2.0: Refactored to use keigai, instead of abaaso
- 2.0.0: Added support for Connect middleware, via `this.use()`
- 2.1.0: Fixed Etag related issues
- 2.2.0: Removed baked in `cookie` & `session` in favor of middleware

## Examples

### Virtual hosts

Virtual host keys are the hostname, and the value is the directory relative to "root". You must set the ***default*** value, otherwise turtle.io will not be able to handle all routes.

```javascript
var turtle = require("turtle.io"),
    config, server;

config = {
	default : "mycompany.com",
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
server.proxy("/github", "https://api.github.com"[, "hostname"]);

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

### default
_String_

***[Required]*** Default hostname to handle requests which are not specified within _vhosts_; must be a valid entry within _vhosts_.

### headers
_Object_

Response headers. CORS is enabled by default.

### index
_Array_

Files to look for when accessing a directory resource.

### lag
_Number_ (70)

Milliseconds to configure `toobusy.maxLag()`.

### logs
_Object_

Logging configuration.

### logs.format
_String_ (%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-agent}i\")

Common Log Format string of tokens, defaulting to standard Virtual Host format.

### logs.level
_String_ ("info")

Minimum Common Log Level which is emitted to `stdout`.

### logs.stdout
_Boolean_ (true)

Override & disable `stdout` emitting by setting to `false`.

### logs.syslog
_Boolean_ (true)

Override & disable `syslog` emitting by setting to `false`.

### logs.time
_String_ (D/MMM/YYYY:HH:mm:ss ZZ)

Format for the date/time portion of a log message.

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

### root
_String (./sites)_

Relative path to the web root directory.

### session
_Object_

[Optional] Session configuration.

* id - Session cookie name (sid)
* valid - Semantic representation of how long a session is valid ("15m")
* gc - Milliseconds between garbage collection of expired sessions (60000)

### ssl.cert
_Object_

[Optional] SSL certificate

### ssl.key
_Object_

[Optional] SSL certificate key/pem

### uid
_Number (null)_

[Optional] UID the server runs as.

### vhosts
_Object_

***[Required]*** Virtual hosts the server will respond for, `key` is the hostname & `value` is the directory relative to `root`.

## API

Please visit [api.turtle.io](http://api.turtle.io)

## License
Copyright (c) 2013 Jason Mulligan  
Licensed under the BSD-3 license.