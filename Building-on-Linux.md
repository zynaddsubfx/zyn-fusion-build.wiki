**IMPORTANT:** not 100% accurate, e.g. assumes you use X11.

If you consider yourself confident enough (and use a deb-based distro with apt-get), you can proceed to TL;DR, otherwise [detailed instruction](#detailed-instruction) is probably what you should proceed to.

### Deb-based (Ubuntu, Debian, Mint..) TL;DR
Following has been tested on fresh Ubuntu 16.04 (64-bit) install. 

**NOTE:** You should uninstall `zynaddsubfx ` (or similar) package if you have one installed before executing last command.

	$ sudo apt-get install build-essential git ruby libtool libmxml-dev automake cmake libfftw3-dev libjack-jackd2-dev liblo-dev libz-dev libasound2-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev libcairo2-dev libfontconfig1-dev bison
	$ git clone https://github.com/zynaddsubfx/zyn-fusion-build
	$ cd zyn-fusion-build
	$ ruby build-linux.rb
	$ tar -jxvf zyn-fusion-linux-64bit-3.0.3-patch1-release.tar.bz2
	$ cd zyn-fusion
	$ sudo bash ./install-linux.sh


**NOTE:** If you don't use [JACK](http://jackaudio.org/) and use ALSA, you can run test software with `zynaddsubfx -O alsa`. Details in `zynaddsubfx -h`.

The install should generate LV2 and VST version of Zyn-Fusion as well as standalone synth.

### 'Detailed' instruction:
Everything below should be done in your terminal emulator as a normal user (not as root).

#### Dependencies
First of all, you need to install dependencies of Zyn-Fusion.

Following has been tested on fresh Ubuntu 16.04 (64-bit) install. Dependencies should suffice on other versions of Ubuntu and other deb-based distributions as well. If you use a different distribution you probably should search for similar packages for your distributions. 

	$ sudo apt-get install build-essential git ruby libtool libmxml-dev automake cmake libfftw3-dev libjack-jackd2-dev liblo-dev libz-dev libasound2-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev libcairo2-dev libfontconfig1-dev bison

You might have some of these packages installed already.

[//]: # (TODO: other distributions)

#### Cloning the repository

To build the software, you need the build script, which is in this repository. To get, it `clone` the repository. After that, change your current directory to cloned repository's one.

	$ git clone https://github.com/zynaddsubfx/zyn-fusion-build
	$ cd zyn-fusion-build

#### Executing the build script

To execute the build script, which is written in Ruby programming language, execute the following. It should ask you for superuser password one or several times.

	$ ruby build-linux.rb

It should generate `demo` and `release` tarballs (archives) that contain zynaddsubfx when finished.
 
#### Installation
**NOTE:** You should remove `zynaddsubfx ` (or similar) package if you have one installed before executing those commands.

Unpack the tarball, change current directory to unpacked folder, execute `install-linux.sh` as a superuser, do what it asks for.

	$ tar -jxvf zyn-fusion-linux-64bit-3.0.3-patch1-release.tar.bz2
	$ cd zyn-fusion
	$ sudo bash ./install-linux.sh

#### Running it

Try to use it in LV2-capable host, VST-capable host or run standalone version via:

	$ zynaddsubfx

**NOTE:** If you don't use [JACK](http://jackaudio.org/) and use ALSA, you can run software with `zynaddsubfx -O alsa`. Details in `zynaddsubfx -h`.