_This is a wiki: feel free to edit this page to improve or complete this guide!_

To learn the Opa language, check out the [online documentation](http://doc.opalang.org/) or the [FAQ wiki page](https://github.com/MLstate/opalang/wiki/Frequently-Asked-Questions).

![opa logo](http://opalang.org/img/opa-cloud-logo.png)

### Table of Contents  

[Installation](#install) | [IDE](#ide) | [Deploy on Cloud Platforms](#cloud-platforms) | [Troubleshooting](#troubleshooting)

<a name="install"></a>
# Installation

 [Mac OS X](#mac) | [Windows](#windows) | [Ubuntu](#ubuntu) | [FreeBSD](#freebsd) | [Arch Linux](#archlinux) | [SUSE](#suse) | [Other Platforms](#other-platforms)

`NEW!` A ready to use [Amazon Image](https://github.com/MLstate/opalang/wiki/Amazon-Image-for-Opa) is available.

<a name="mac"></a>
## Mac OS X

Download the [Mac OS X package](http://opalang.org/get.xmlt), open it and follow the instructions.

__Note:__ Starting with Xcode 4.3, Apple does not install command line tools by default anymore. To do so, install Xcode, then go to `Preferences > Downloads > Components > Command Line Tools` and click `Install`. You can also directly download `Command Line Tools` for Xcode without getting Xcode.

Open your terminal (hit `CMD-space` to open Spotlight and search `Terminal`) and try this:

     opa create myapp
     cd myapp
     make run

<a name="windows"></a>
## Windows

Download a [Windows executable](http://opalang.org/get.xmlt), open it and follow the instructions.

SublimeText is the recommended IDE on Windows. [More information](#sublimetext).

__Note:__ Windows 32-bit isn't supported for the moment.

<a name="ubuntu"></a>
## Ubuntu

Copy the link to the [Ubuntu package](http://opalang.org/get.xmlt) you want to install.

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

Follow those [instructions](http://www.freshports.org/lang/opa/).

<a name="archlinux"></a>
## Arch Linux

Download and run this [`PKGBUILD`](https://aur.archlinux.org/packages.php?ID=61389).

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

To deploy on dotCloud, clone the [Opa on dotCloud configuration example](https://github.com/cedricss/opa-on-dotcloud).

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

You can [download](http://www.sublimetext.com/2) and try SublimeText for free.
Follow those [instructions](https://github.com/MLstate/OpaSublimeText) to install the Opa mode. 

__Note:__ This mode works on all platforms.

## Emacs and Vim

Follow those [instructions](http://doc.opalang.org/manual/Getting-Opa/Setting-up-your-editor).

## BBEdit

Try this [basic mode](https://github.com/hbbio/BBEOpa).

<a name="troubleshooting"></a>
# Troubleshooting

If you have some errors, the dedicated [troubleshooting page](https://github.com/MLstate/opalang/wiki/Troubleshooting) may help.