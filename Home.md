Welcome to the medic wiki!


***

# Building
Required:
[SCons](http://www.scons.org)

Download and initialize medic.
```sh
$ git clone https://github.com/sol-ansano-kim/medic
$ cd medic
$ git submodule update --init
```

build
```sh
$ scons with-maya=<Version or Maya install directory>
```
parallel  build
```sh
$ scons with-maya=<Version or Maya install directory> -j<jobs num>
```

***

Plugin

***