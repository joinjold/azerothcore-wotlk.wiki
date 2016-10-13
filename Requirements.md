Welcome to the azerothcore-wotlk wiki!
GNU/Linux

Debian-based

sudo apt-get install git cmake make gcc g++ clang libmysqlclient-dev libssl-dev libbz2-dev libreadline-dev libncurses-dev mysql-server

sudo apt-get install libace-6.* libace-dev

Mac OS X

Install XCode using the App Store, then open the terminal and type:

xcodeselect --install

For those who don't have Homebrew installed, you can easily install it typing:

ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Then use it to install the required packages:

brew update

brew install openssl readline cmake ace coreutils bash bash-completion

Windows

Install Visual Studio >= 14 ( 2015 update 3 Desktop Community )

Install CMake version >= 2.8

Install latest version of Git Extensions

MySQL Server Community Edition ( 5.6 or 5.5 )

Mysql Development File

These files are shipped with MySQL Server but to make it easier we packed the libs and include files for both 32 bits and 64 bits.

Extract the files to a known location, e.g, C:\MySQL, directory structure must be following: C:\MySQL\include and C:\MySQL\lib\debug (Move libmysql.dll and libmysql.lib there)

Install OpenSSL version 1.0.x (Do not install the Light version)

Download the 64bit version. Or you can get both if you plan to compile both 32 and 64bit, they can coexist side by side.

Find the 64bit version by finding the latest  Win64 OpenSSL that is NOT the "light" version.

Example: Win64 OpenSSL v1.0.1p
Find the 32bit version by finding the latest  Win32 OpenSSL that is NOT the "light" version.

Example: Win32 OpenSSL v1.0.1p
Note #1: If you get a "Missing Microsoft Visual C++ 2008 Redistributables" error message while installing OpenSSL, download the  Microsoft Visual C++ 2008 Redistributable Package (x64)  (1.7MB Installer) and install it. If you need 32bit support, download and install the  Microsoft Visual C++ 2008 Redistributable Package (x86) .

_Note #2: While installing OpenSSL, choose The OpenSSL binaries (/bin) directory (NOT "The Windows system directory") when given the choice on where to copy the OpenSSL DLLs. These DLLs will need to be located easily for Core Installation