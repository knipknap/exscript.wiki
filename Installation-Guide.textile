h1. Installing the dependencies

Exscript requires the following software to be already installed on your system:

# Any Linux/Unix should work. Exscript is tested on Ubuntu, AIX, and Solaris.
# Paramiko
# Python 2.6 or later
# Python's Setuptools
# The python-crypto (pycrypto) module 2.0.1 or later

h1. Downloading Exscript

Download the latest package from here:

"http://github.com/knipknap/exscript/downloads":http://github.com/knipknap/exscript/downloads

Alternatively, you may also download the latest "development version":http://github.com/knipknap/exscript/tarball/master or use the Git client to download the code using the following commands:

bc. git clone git://github.com/knipknap/exscript

h1. Installing Exscript

Unpack the file, and in the root directory of the package, execute the following command:

bc. sudo make install

That should be it. If Python's setuptools is configured correctly, the installation should just work. You can test if all is fine by typing

bc. exscript --help

If this prints the Exscript help, your installation is complete.

h1. Running the automated test suite

Exscript comes with a large number of automated tests. To run them, cd into the root of the Exscript package and execute the following command to test your installation.

bc. make tests

There shouldn't be any errors, so if something comes up "please file a bug":https://github.com/knipknap/exscript/issues. If it still does not work, just "let me know":mailto:knipknap@gmail.com and I will help.
