# Troubleshooting
Hello Everyone, 

I want to start web development with opa, but I run into some difficulties ; so I am asking for some pieces of advice :

1. I am using ubuntu LTS 12.04
2. when I tried the follwing command

              sudo apt-get install make nodejs npm

I got the follwing message : 

       Reading package lists... Done
       Building dependency tree       
       Reading state information... Done
       make is already the newest version.
       You might want to run 'apt-get -f install' to correct these:
       The following packages have unmet dependencies:
       nodejs : Depends: rlwrap but it is not going to be installed
          Conflicts: npm
       npm : Depends: node-node-uuid but it is not going to be installed
              Depends: node-request but it is not going to be installed
              Depends: node-mkdirp but it is not going to be installed
              Depends: node-minimatch but it is not going to be installed
              Depends: node-semver but it is not going to be installed
              Depends: node-ini but it is not going to be installed
              Depends: node-graceful-fs but it is not going to be installed
              Depends: node-abbrev but it is not going to be installed
              Depends: node-nopt but it is not going to be installed
              Depends: node-fstream but it is not going to be installed
              Depends: node-rimraf but it is not going to be installed
              Depends: node-tar but it is not going to be installed
              Depends: node-which but it is not going to be installed
       E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).

So what to do about these dependencies issue ? The next commands could not/are not going to work of course.

Some other issue : the path for weget should be : download.opalang.org/ubuntu/i386/opa_1....deb

## Errors on startup

I have this error when I start my application:

```
events.js:66
        throw arguments[1]; // Unhandled 'error' event
                       ^
Error: listen EADDRINUSE
    at errnoException (net.js:776:11)
    at Server._listen2._connectionKey (net.js:917:26)
    at process.startup.processNextTick.process._tickCallback (node.js:244:9)
```

`EADDRINUSE` basically means the listening port is already used by an other service. Stop the service listening on the port or choose another one, for example:

```
./myapp.js --port 9090
```

By default the http server will listen on the port `8080`.

----

My app doesn't start and is stuck to:

	DbGen/Mongo Launching MongoDB with --pidfilepath /tmp/opaMongo.pid --noprealloc --bind_ip 0.0.0.0 --dbpath /home/ubuntu/.opa/mongo/data --fork --logpath /home/ubuntu/.opa/mongo/mongo.log

Try to start your app giving explicitly your mongo database host and port (`27017` is the default mongoDB port):

	./myapp.js --db-remote localhost:27017

----

I have this error on startup:

		module.js:340
	    throw err;
	    ^
	Error: Cannot find module 'formidable'
	    at Function.Module._resolveFilename (module.js:338:15)
	    at Function.Module._load (module.js:280:25)
	    at Module.require (module.js:362:17)
	    at require (module.js:378:17)
	    at Object.<anonymous> (/usr/local/lib/opa/stdlib/server.opp/serverNodeJsPackage.js:98:21)
	    at Module._compile (module.js:449:26)
	    at Object.Module._extensions..js (module.js:467:10)
	    at Module.load (module.js:356:32)
	    at Function.Module._load (module.js:312:12)
	    at Module.require (module.js:362:17)

Check if the required node modules are installed, if not:

	npm install mongodb formidable nodemailer simplesmtp imap
	# use -g option to install those module in a central location

If it still fails to find your modules, define explicitly a node path:

	export NODE_PATH=path/to/node_modules

----

I have this error on startup:

	DbGen/Mongo Can not create directory '/home/ubuntu/.opa/mongo'

Try to start your app again or create this directory:

	mkdir -p ~/.opa/mongo