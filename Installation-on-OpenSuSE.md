By Sreeram Radhakrishnan [https://github.com/sreeram-radhakrishnan]

First install gmt-6.3. Before that we need extra packages and libraries. There will be two options in SuSe whether to install them with Yast2 or zypper.

Dependencies:
cmake, gcc, gcc-devel, glib-devel, cmake, libstdc++-devel, libstdc++6-devel-gcc, glibc-devel, magick, ffmpeg, geos, gdal, GraphicsMagick, netcdf, netcdf-devel, etc ... we probably need others like Openmpi, Blas. try to install their devel versions.

Installation of GMT at `/usr/local`
```
sudo -i
cd /usr/local/
wget https://github.com/GenericMappingTools/gmt/archive/refs/tags/6,3,0.tar.gz Tar -xvf 6.3.0.tar.gz
cd gmt-6.3.0/
mkdir build
cd build/
gmt-6.3.0/build> cmake ..
gmt-6.3.0/build> make
gmt-6.3.0/build> sudo make install
```

Installation of GMTSAR at `/usr/local`, follow the wiki page step 2-5. 

