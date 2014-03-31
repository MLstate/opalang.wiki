Vagrant box
-----------
The easiest way to develop in Opa on most platforms is to use a vagrant box. Install [vagrant](http://www.vagrantup.com/) (and [VirtualBox](http://virtualbox.org) on some platforms).

Download the [opa box torrent](http://opalang.org/Opa%20vagrant%20box.torrent) and run
```sh
vagrant box add opa opa.box
mkdir opa
cd opa
vagrant init opa
```

The box is a linux system running in a VM that contains a pre-built Opa system with all dependencies.
Once the box is created, run:

```sh
vagrant up
vagrant ssh
```

to start the VM and log into it.