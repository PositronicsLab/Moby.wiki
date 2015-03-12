## Dependencies

### Architecture
* Linux is the officially supported OS.
* __Moby__ works on OS X if you can get OpenSceneGraph installed (or do not care to use __Moby__'s rendering tools) 
* __Moby__ is not supported on Windows (and, anecdotally, is difficulty to install)

### Installing binary packages
# Installing __Moby__ on Debian/Ubuntu from binaries

Make sure you have installed [Ravelin](http://github.com/PositronicsLab/Ravelin) first.

Then, add ppa gwu-positronics/moby to your software sources, update, and install __Moby__:
```
$ sudo add-apt-repository ppa:gwu-positronics/moby
$ sudo apt-get update
$ sudo apt-get install moby
```

### Required packages for building from source
* cmake
* libqhull-dev 
* libxml2-dev
* liblapack3-dev
* libatlas-dev
* libopenscenegraph-dev
* libboost-dev

# Installing __Moby__ from source
One installs __Moby__ from source using a standard CMake process (i.e., creating a build directory, running `cmake`, then `make`, then `make install`):
```
Moby $ mkdir build
Moby $ cd build/
Moby/build $ cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo 
Moby/build $ make
Moby/build $ sudo make install
```

## Optional packages when building from source
* _boost odeint_ This package will allow one to use advanced integrators from the Boost library


[[Wiki home|Home]]