CentOS7 is not that old. The main problem is its yum stopped updating libraries thus causing a bunch of problems for installing newer software. Here is a brief instruction on how to by-pass the old yum to install `GMT` and `GMTSAR` with `Homebrew`.

If you directly try to install `Homebrew`, it'll complain that the `curl` and `git` versions are too old. So the first step is

1) Install `curl` from https://curl.se/download.html and `git` from https://github.com/git/git/tags. You'll need to make sure that the newer executables are closer to you in `$PATH`, or setup your environment variable `HOMEBREW_CURL_PATH` and `HOMEBREW_GIT_PATH` to your newly installed curl and git.

Then you should be ready to install Homebrew.

2) Install homebrew with `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` 

Now you have a new package manager, you could install `GMT` and some other dependencies

3) Run `brew install gmt` to get a pretty up-to-date version of `GMT`, and then `brew install gs wget curl git gcc autoconf make cmake libtiff ncview ...`, whatever you think needs to be updated

Then you could download `GMTSAR` from Github and compile it

4) Follow the WikiPage (https://github.com/gmtsar/gmtsar/wiki/GMTSAR-Wiki-Page) step 2 and 3. Note that your ./configure may fail because of the really old c-compliers. You could fix that by setting your complier to the newly installed `gcc-??` from `Homebrew`, with `setenv CC gcc-??` and `setenv GCC gcc-??` or for bash `export GCC=gcc-??` and `export CC=gcc-??`. Some newer versions of gcc could be picky on multiple definitions so in order to pass the compilation, you may need to add `-z muldefs` to your `CFLAGS` and `LDFLAGS`.

5) Once you have a config.mk (configured or copied from somewhere else), you'll need to manually check whether the located libraries are indeed the one you want to use. e.g., the default tiff lib on my system are at 
```
TIFF_INC = /usr/local/include
TIFF_LIB = /usr/local/lib
```
However, when I run `$ locate libtiff | grep linuxbrew | grep tiffio.h` it tells me that the lib installed with `Homebrew` is at
```
/home/linuxbrew/.linuxbrew/Cellar/libtiff/4.5.0/include/tiffio.h
/home/linuxbrew/.linuxbrew/Cellar/libtiff/4.5.0/include/tiffio.hxx`
```
So you could manually change that. At the very end I attached a config.mk file I used for my own CentOS installation.

6) Once you figured out all the libraries and libs, when you compile it still may complain that your `ld` could not find its right `GLIBC`. But clearly you've installed them with `Homebrew`. I am not sure why, but you can find the libs and include files from your Cellar (in your Homebrew installation directory), and mv them to the lib and include directories under your Homebrew installation directoreis and mv the corresponding executables to the bin directories. You may also want to do the same for your `ld` from `binutils` if the version is too old. 

7) Finally, hit `make` and `make install`, and your `GMTSAR` is ready to go and you should be able to install lots of newer libraries with `Homebrew`.


An example of my config.mk
```
#-------------------------------------------------------------------------------
#       $Id: config.mk.in 227 2015-08-12 00:25:27Z pwessel $
#
#       Standard Makefile Macro Setup for GMTSAR
#
# Edit this file only, NOT the makefile itself.
#-------------------------------------------------------------------------------
# The purpose of this section is to contain common make macros
# that should be processed by every execution of that utility.
#-------------------------------------------------------------------------------

# POSIX shell.  On some platforms it is not /bin/sh.
SHELL           = /bin/sh

# Installation Directories:
PACKAGE_TARNAME = gmtsar
GMTSARHOME      = /home/linuxbrew/softwares/GMTSAR
ORBITS_DIR      = /home/linuxbrew/softwares/orbits
TIFF_INC        = /home/linuxbrew/.linuxbrew/Cellar/libtiff/4.5.0/include
TIFF_LIB        = /home/linuxbrew/.linuxbrew/Cellar/libtiff/4.5.0/lib
LALIBS          =  -lopenblas
prefix          = /home/linuxbrew/softwares/GMTSAR
exec_prefix     = ${prefix}
bindir          = $(DESTDIR)${exec_prefix}/bin
sharedir        = $(DESTDIR)/home/linuxbrew/softwares/GMTSAR/share/gmtsar

# GMTSAR version number
GMTSAR_VERSION = 6.2.0

# Compilers, if $CC not set in environment
CC              = gcc-13

# Preprocessing:
CPP             = gcc-13 -E
CPPFLAGS        = $(INCLUDES) $(DEFINES)
HDF5_CPPFLAGS   = -I/tmp/hdf5-20230501-12132-9te39j/hdf5-1.14.0/src/H5FDsubfiling -I/home/linuxbrew/.linuxbrew/opt/libaec/include -I/home/linuxbrew/.linuxbrew/opt/zlib/include -I/home/linuxbrew/.linuxbrew/Cellar/hdf5/1.14.0/include
HDF5_LDFLAGS    = -L/home/linuxbrew/.linuxbrew/opt/libaec/lib -L/home/linuxbrew/.linuxbrew/opt/zlib/lib -L/home/linuxbrew/.linuxbrew/Cellar/hdf5/1.14.0/lib

#-------------------------------------------------------------------------------
#       Math library specification 
#       (Will most of the time be -lm, on Solaris -lsunmath -lm)
#-------------------------------------------------------------------------------
#
LIBS            = -lm
HDF5_LIBS       = -lm -ldl -lz -lsz  -lhdf5 -lhdf5_cpp
#
#-------------------------------------------------------------------------------
#       Miscellaneous Standard Utilities
#-------------------------------------------------------------------------------
#
INSTALL         = /usr/bin/install -c
AWK             = gawk
AR              = ar
RANLIB          = ranlib
CSH             = csh
LD              = ld
LN_S            = ln -s
GNUTAR          = :
#
#-------------------------------------------------------------------------------
#       Required directives for GMT includes and library
#-------------------------------------------------------------------------------
GMT_INC         = -I/home/linuxbrew/.linuxbrew/include/gmt
GMT_LIB         = -L/home/linuxbrew/.linuxbrew/lib -lgmt
#
#-------------------------------------------------------------------------------
#
#-------------------------------------------------------------------------------
#       Required directives for GMTSAR library
#-------------------------------------------------------------------------------
GMTSAR          = -L/home/linuxbrew/softwares/GMTSAR/gmtsar -lgmtsar
#
#-------------------------------------------------------------------------------
#       Compiler switches and linker flags
#-------------------------------------------------------------------------------
#
CFLAGS          =  -O2 -Wall -m64 -fPIC -fno-strict-aliasing -std=c99 -z muldefs
LDFLAGS         =  -m64 -s -Wl,-rpath,/home/linuxbrew/.linuxbrew/lib -z muldefs
#
#-------------------------------------------------------------------------------
#       Shared library file extension. Examples:
#       Solaris, Linux, IRIX: so        HP: sl          Mac OS X: dylib
#       SL_VERSION is extension for versioned shared libraries. Examples:
#       Linux: so.<version>             Mac OS X: <version>.dylib
#       Set SL_VERSION = $(SL) to prevent the creation of versioned shared libraries
#-------------------------------------------------------------------------------
#
SL              = so
SL_VERSION      = $(SL)
#
#-------------------------------------------------------------------------------
#       Set  LIBEXT = a      to create static libraries (default)
#       Set  LIBEXT = $(SL)  to create shared libraries (and set SL below)
#-------------------------------------------------------------------------------
#
LIBEXT          = a
#-------------------------------------------------------------------------------
#       Linker switch for building shared libraries
#       SunOS: -G  HP-UX: -b  Linux,IRIX: -shared
#-------------------------------------------------------------------------------
#
LD_OPT          =
#-------------------------------------------------------------------------------
```