_This is a wiki: feel free to edit this page to improve or complete this guide!_

To learn the Opa language, check out the [online documentation](http://doc.opalang.org/) or the [FAQ wiki page](https://github.com/MLstate/opalang/wiki/Frequently-Asked-Questions). 

![opa logo](http://opalang.org/img/opa-cloud-logo.png)

### Table of Contents  

- [Installation](#install)
   * [Mac OS X](#mac)
   * [Windows](#windows)
   * [Ubuntu](#ubuntu)
   * [FreeBSD](#freebsd)
   * [Arch Linux](#archlinux)
   * [SUSE](#suse)
   * [Other Platforms](#other-platforms)
- [IDE](#ide)

- [Deploy on Cloud Platforms](#cloud-platforms)
   * [dotCloud](#dotcloud)
   * [Cloud Foundry (and other)](#cloud-foundry)
- [Troubleshooting](#troubleshooting)

<a name="install"></a>
# Installation

<a name="mac"></a>
## Mac

Download the [Mac OS X package](http://opalang.org/get.xmlt), open it and follow the instructions.

__Note:__ Starting with Xcode 4.3, Apple does not install command line tools by default anymore. To do so, install Xcode, then go to `Preferences > Downloads > Components > Command Line Tools` and click `Install`. You can also directly download `Command Line Tools` for Xcode without getting Xcode.

Open your terminal (hit `CMD-space` to open Spotlight and search `Terminal`) and try this:

     opa create myapp
     cd myapp
     make run

<a name="windows"></a>
## Windows

Download an executable [here](http://opalang.org/get.xmlt), open it and follow instructions.

SublimeText is the recommended IDE on Windows. More information [below](#sublimetext).

__Note:__ Windows 32-bit isn't supported for the moment.

<a name="ubuntu"></a>
## Ubuntu

Copy the link to the [Ubuntu package](http://opalang.org/get.xmlt) you want to install

Install Opa:

	wget http://download.opalang.org/ubuntu/opa_1.0.X%2BbuildXXXX_XXXX.deb
	sudo dpkg -i opa_1.0.X+buildXXXX_XXXX.deb 

Install nodejs, npm and make:

	sudo apt-get install python-software-properties
	sudo add-apt-repository ppa:chris-lea/node.js
	sudo apt-get update
	sudo apt-get install make nodejs npm

Install required modules:

	sudo npm install -g mongodb formidable nodemailer simplesmtp imap

And try:

    opa create myapp
    cd myapp
    make run

See [troubleshooting](#troubleshooting) section below if necessary.

<a name="freebsd"></a>
## FreeBSD

Follow instructions [here](http://www.freshports.org/lang/opa/).

<a name="archlinux"></a>
## Arch Linux

Download and run the `PKGBUILD` [here](https://aur.archlinux.org/packages.php?ID=61389).

<a name="suse"></a>
## SUSE

Copy the link to the [Linux package](http://opalang.org/get.xmlt) you want to install.

Install Opa:

	curl http://download.opalang.org/linux/opa_1.0.X+buildXXXX_XXXX.run > opa.run
	chmod a+x opa.run
	./opa.run 

Install nodejs, npm and make:

	zypper ar http://download.opensuse.org/repositories/devel:/languages:/nodejs/openSUSE_XX.X/ NodeJSBuildService
	# replace XX.X with your SUSE version
	zypper in make nodejs nodejs-devel

Install required modules:

	npm -g install mongodb formidable nodemailer simplesmtp imap

And try:

	opa create myapp
	cd myapp
	make run

See [troubleshooting](#troubleshooting) section below if necessary.

<a name="other-platforms"></a>
# Other Platforms

You can try the [packages](http://opalang.org/get.xmlt) on other platforms and add a section to this page if you have succeeded.

If necessary, compile and hack Opa [sources](https://github.com/MLstate/opalang#opa). And send a pull-request if you have a fix to share.

<a name="cloud-platforms"></a>
# Deploy on Cloud Platforms

<a name="dotcloud"></a>
## dotCloud

To deploy on dotCloud, clone this configuration example: https://github.com/cedricss/opa-on-dotcloud

<a name="cloud-foundry"></a>
## Cloud Foundry (and other)

Opa applications run on top of Node.js and mongoDB. So any platform that supports Node.js and mongoDB should work. Here is an example to access to environment variables in Opa:

	import-plugin unix

	get_env = %% BslSys.get_env_var %%
	port = Int.of_string(Option.default("8080", get_env("VCAP_APP_PORT")))

	Server.start({ Server.http with ~port }, { ~custom })

<a name="ide"></a>
# IDE

<a name="sublimetext"></a>
## SublimeText

This is the most complete IDE for Opa. The [Opa mode](https://github.com/MLstate/OpaSublimeText) offers:

- Syntax highlighting
- Build system
- Save and build automatically
- Code completion
- Contextual access to the online API documentation
- Snippets 
- Tutorials 

You can download and try SublimeText for free [here](http://www.sublimetext.com/2).
Follow instructions [here](https://github.com/MLstate/OpaSublimeText) to install the Opa mode. 

__Note:__ This mode works on all platforms.

## Emacs and Vim

Follow instructions [here](http://doc.opalang.org/manual/Getting-Opa/Setting-up-your-editor).

## BBEdit

Try this [basic mode](https://github.com/hbbio/BBEOpa).

<a name="troubleshooting"></a>
# Troubleshooting

### Errors on startup

----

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

`EADDRINUSE` basically means the listening port is already used by an other service. Stop the service listening on the port or choose an other one, for example:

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

Try to start your app again or create those directories:

	mkdir -p ~/.opa/mongo