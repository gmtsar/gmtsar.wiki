h1. Installation of GMT and GMTSAR with Homebrew

1) Download and install orbit files in /usr/local/orbits:
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

2) Install stable version 5.8 with Homebrew
 <pre>
xcode-select --install
brew tap dsandwell/homebrew-insar
brew install gmtsar  </pre>

h1. Installation of GMT v5 and GMTSAR with Macports 

1) Install stable version 5.7 with Macports 
If you need ERS and Envisat orbits them put them in /usr/local/orbits as described in the Homebrew install.
(make sure XCODE is installed including the *.h files in /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg)
 <pre>
sudo port install gmtsar  </pre>


h1. Installation of GMT and GMTSAR with package managers and GITHUB

1) Install GMT (5.2.1 or later but NOT version 6 yet) first with *all* optional libraries (GDAL and PCRE, plus FFTW3 and LAPACK for Linux).
* Linux: Depending on your OS version a GMT package may exist (see below).  if not, see "Building Instructions":http://gmt.soest.hawaii.edu/projects/gmt/wiki/BuildingGMT
* OS X (Macports):
* <pre>
sudo port install gdal +curl +geos +hdf5 +netcdf +tiff
sudo port install gmt5
sudo port install autoconf
</pre>
* OS X (Fink):
* <pre>
sudo fink install libtiff5
sudo fink install szip
sudo fink install gmt5
</pre>

2) Install extra libraries.  Note that depending on your OS version the actual version numbers in some of the packages below _may_ differ):
* Ubuntu 14.04 LTS:
* <pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
Install GMT from source since no GMT version >= 5 in 14.04.
</pre>
* Ubuntu 16.06 LTS:
* <pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
sudo apt-get install libgmt-dev
sudo apt-get install gmt gmt-dcw gmt-gshhg
sudo apt-get install gmt
</pre>
* CentOS 7:
* <pre>
sudo yum install svn autoconf gcc-c++ libtiff-devel libhdf5-devel
sudo yum install gmt-devel
</pre>
* Fedora 23:
* <pre>
sudo yum install csh subversion autoconf  gcc-c++libtiff-devel hdf5-devel
(need fftw-developer for faster execution.)
sudo yum install gmt
</pre>

3) Download and install orbit files and place in suitable directory (e.g., /usr/local/orbits):
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

4) Download GMTSAR GITHUB in a suitable directory:
<pre>sudo -i
cd /usr/local
git clone --branch 5.8 https://github.com/gmtsar/gmtsar GMTSAR
or
checkout the master version for more new but not stable features. 
git clone https://github.com/gmtsar/gmtsar GMTSAR
</pre>


5) Make and install GMTSAR (change the orbits directory if different):
<pre>
cd GMTSAR
autoconf
./configure --with-orbits-dir=/usr/local/orbits
make
make install

</pre>
6) Add the executables to your path (for csh or tcsh):
<pre>
cd ~
#
#   edit your .tcshrc file and add the following lines
#
        setenv GMTSAR /usr/local/GMTSAR
        setenv PATH $GMTSAR/bin:"$PATH"
</pre>
or
<pre>
cd ~
#  edit your .bashrc file and add the following lines
        export GMTSAR=/usr/local/GMTSAR
        export PATH=$GMTSAR/bin:"$PATH"
</pre>
**Installation of GMT and GMTSAR with Homebrew**

1) Download and install orbit files in /usr/local/orbits:
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

2) Install stable version 5.7 with Homebrew
 <pre>
xcode-select --install
brew tap dsandwell/homebrew-insar
brew install gmtsar  </pre>

**Installation of GMT v5 and GMTSAR v5.7 with Macports** 

1) Install stable version 5.7 with Macports 
(make sure XCODE is installed)
<pre>
sudo port install gmtsar
</pre>

**Installation of GMT and GMTSAR with package managers and github or subversion control**

1) Install GMT first with *all* optional libraries (GDAL and PCRE, plus FFTW3 and LAPACK for Linux).
* Linux: Depending on your OS version a GMT package may exist (see below). 

* OS X (Macports):
<pre>
sudo port install gdal +curl +geos +hdf5 +netcdf +tiff
sudo port install gmt5
sudo port install autoconf
</pre>
* OS X (Fink):
<pre>
sudo fink install libtiff5
sudo fink install szip
sudo fink install gmt5
</pre>

2) Install extra libraries.  Note that depending on your OS version the actual version numbers in some of the packages below _may_ differ):
* Ubuntu 14.04 LTS:
<pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
Install GMT from source since no GMT version >= 5 in 14.04.
</pre>
* Ubuntu 16.06 LTS:
<pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
sudo apt-get install libgmt-dev
sudo apt-get install gmt gmt-dcw gmt-gshhg
sudo apt-get install gmt
</pre>
* CentOS 7:
<pre>
sudo yum install svn autoconf gcc-c++ libtiff-devel libhdf5-devel
sudo yum install gmt
</pre>
* Fedora 23:
<pre>
sudo yum install csh subversion autoconf  gcc-c++libtiff-devel hdf5-devel
(need fftw-developer for faster execution.)
sudo yum install gmt
</pre>

3) Download and install orbit files and place in suitable directory (e.g., /usr/local/orbits):
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

4) Download GMTSAR branch 5.7 via github or subversion in a suitable directory:
<pre>sudo -i
cd /usr/local
git clone --branch 5.7 https://github.com/gmtsar/gmtsar.git GMTSAR
OR
svn checkout svn://gmtserver.soest.hawaii.edu/GMTSAR/branches/5.7 GMTSAR
</pre>

5) Make and install GMTSAR (change the orbits directory if different):
<pre>
cd GMTSAR
autoconf
./configure --with-orbits-dir=/usr/local/orbits
make
make install

</pre>
6) Add the executables to your path (for csh or tcsh):
<pre>
cd ~
#
#   edit your .tcshrc file and add the following lines
#
        setenv GMTSAR /usr/local/GMTSAR
        setenv PATH $GMTSAR/bin:"$PATH"
</pre>
or
<pre>
cd ~
#  edit your .bashrc file and add the following lines
        export GMTSAR=/usr/local/GMTSAR
        export PATH=$GMTSAR/bin:"$PATH"
</pre>