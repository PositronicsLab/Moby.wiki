## Dependencies

### Architecture
* Linux is the officially supported OS.
* Works on OS X.
* Unsupported on Windows (and, anecdotally is difficulty to install)

### Required packages
* cmake
All remaining packages should be development versions.
* qhull 
* libxml2
* lapack3
* atlas
* openscenegraph
* boost

## Recommended packages
* boost odeint

# Installing __Moby__ from source
* standard CMake process

# Installing __Moby__ on Debian/Ubuntu from binaries
* add ppa jhshannon17/moby to your software sources, update, and install moby
'''
    $ sudo add-apt-repository ppa:jhshannon17/moby
    $ sudo apt-get update
    $ sudo apt-get install moby
'''

[[Wiki home|Home]]