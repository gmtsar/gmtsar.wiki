__Installation of GMT and GMTSAR with Homebrew__

1) Download and install orbit files in /usr/local/orbits:
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

2) Install stable version 6.2 with Homebrew (now working with M1 Mac)
 <pre>
xcode-select --install
brew tap dsandwell/homebrew-insar
brew install wget
brew install gmtsar  </pre>

__Installation of GMT and GMTSAR with package managers and GITHUB__

1) Install extra libraries.  Note that depending on your OS version the actual version numbers in some of the packages below _may_ differ). The libraries below may require other libraries; use `sudo apt[-get] install -y` to automatically select `yes`.
* Ubuntu 14.04 LTS:
<pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev wget
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
Install GMT from source since no GMT version >= 5 in 14.04.
</pre>
* Ubuntu 16.06 LTS/20.0:
<pre>
sudo apt-get install csh subversion autoconf libtiff5-dev libhdf5-dev wget
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
sudo apt-get install g++
sudo apt-get install libgmt-dev
sudo apt-get install gmt-dcw gmt-gshhg (16.0 LTS)
sudo apt-get install gmt
</pre>
* Ubuntu 20.0:
<pre>
sudo apt install csh subversion autoconf libtiff5-dev libhdf5-dev wget
sudo apt install liblapack-dev
sudo apt install gfortran
sudo apt install g++
sudo apt install libgmt-dev
sudo apt install gmt-dcw gmt-gshhg
sudo apt install gmt
</pre>
* CentOS 7:
<pre>
sudo yum install svn autoconf gcc-c++ libtiff-devel hdf5-devel wget
sudo yum install gmt
</pre>
* Fedora 23:
<pre>
sudo yum install csh subversion autoconf  gcc-c++ libtiff-devel hdf5-devel wget
(need fftw-developer for faster execution.)
sudo yum install gmt
</pre>

2) If you need to process ERS or ENVISAT data (1992-2011), download and install orbit files and place in suitable directory 
(e.g., /usr/local/orbits, and specify this path in step 4 with configure):
<pre>
http://topex.ucsd.edu/gmtsar/tar/ORBITS.tar
sudo -i
cd /usr/local
mkdir orbits
cd orbits
tar -xvf ~/Downloads/ORBITS.tar # (need full path to ORBITS.tar)
</pre>

3) Download GMTSAR GITHUB suitable directory:
<pre>sudo -i
cd /usr/local
git clone --branch 6.2 https://github.com/gmtsar/gmtsar GMTSAR
#   or
#   checkout the master version for more new but not stable features. 
git clone https://github.com/gmtsar/gmtsar GMTSAR
#   or for UBUNTU 14, 16 where only gmt5 is available, use V5.8
git clone --branch 5.8 https://github.com/gmtsar/gmtsar GMTSAR
exit

#  make youself the owner of this directory
cd /usr/local
sudo chown -R $USER GMTSAR
</pre>

4) Make and install GMTSAR (change the orbits directory if different):
<pre>
cd GMTSAR
autoconf
autoupdate
./configure --with-orbits-dir=/usr/local/orbits
make
make install

</pre>
5) Add the executables to your path (for csh or tcsh):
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

__Installing Ubuntu virtual machine with GMTSAR pre-installed__
1) Download VirtualBox or VMware, or any virtual machine that could load the .ova format (1.0).
2) Download the Ubuntu VM that has GMTSAR and all dependencies (including GMT) installed. http://topex.ucsd.edu/gmtsar/tar/Ubuntu20.0_GMTSAR6.1.ova
3) Load the VM into your VirtualBox or VMware, and start the system. The password is `gmtsar`
4) Open a terminal and type `esarp`, you should see the following message popping out.
```
esarp [GMTSAR] - Produce SAR processed image
Usage: esarp filein.PRM fileout.SLC [R4]
```
5) The current system has 8GB RAM and 50GB disk space allocated. To acquire more, use your VirtualBox/VMware settings to allocate more or extend disks with shared folders or external disks. 

