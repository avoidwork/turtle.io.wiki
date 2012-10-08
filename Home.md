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
server.proxy(server.config.api, "/api");
server.proxy(server.config.api, "/api/[a-z]+");
server.proxy(server.config.api, "/api/[a-z]+/[a-z0-9]+");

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

### logs
_Object_

Logging configuration.

### root
_String (./sites)_

Relative path to the web root directory.

### vhosts
_Object_

Virtual hosts the server will respond for, `key` is the hostname & `value` is the directory relative to `root`.

## API

## License
Copyright (c) 2012 Jason Mulligan  
Licensed under the BSD-3 license.