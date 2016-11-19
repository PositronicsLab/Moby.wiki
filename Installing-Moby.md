### Architecture
* Linux is the officially supported OS.
* __Moby__ works on OS X if you can get OpenSceneGraph installed (or do not care to use __Moby__'s rendering tools) 
* __Moby__ is not supported on Windows (and, anecdotally, is difficulty to install)

### Installing __Moby__ on Debian/Ubuntu from binaries

__Moby__ uses __Ravelin__ to ensure correctness of kinematics and dynamics computations through frame checking (ensuring that quantities are defined in identical frames before performing arithmetic on them). 
Before installing __Moby__, install [Ravelin](http://github.com/PositronicsLab/Ravelin) first.

Then, add ppa gwu-positronics/moby to your software sources, update, and install __Moby__:
```
$ sudo add-apt-repository ppa:gwu-positronics/moby
$ sudo apt-get update
$ sudo apt-get install moby
```

### Installing __Moby__ from source

#### The following packages are required for building from source:
* cmake
* libqhull-dev 
* libxml2-dev
* liblapack3-dev
* libatlas-dev
* libopenscenegraph-dev
* libboost-dev
```
$ sudo apt-get install cmake libqhull-dev libxml2-dev liblapack3-dev libatlas-dev libopenscenegraph-dev libboost-dev
```

#### Install Ravelin
Before installing __Moby__, install [Ravelin](http://github.com/PositronicsLab/Ravelin) first.

#### Download the source code
You can then download the source from _Github_. We ensure that the standard (master) branch builds and works at (nearly) all times:
```
$ git clone https://github.com/PositronicsLab/Moby
$ cd Moby
```

#### Configure and build
Now install __Moby__ from source using a standard CMake process (i.e., create a build directory, run `cmake`, then `make`, then `make install`):

```
Moby $ mkdir build
Moby $ cd build/
Moby/build $ cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo 
Moby/build $ make
Moby/build $ sudo make install
```

#### Optional packages when building from source
* _boost odeint_ This package will allow one to use advanced integrators from the Boost library


[[Wiki home|Home]]