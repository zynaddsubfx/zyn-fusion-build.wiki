**IMPORTANT:** not 100% accurate, e.g. assumes you use X11.

If you consider yourself confident enough (and use a deb-based distro with apt-get), you can proceed to TL;DR, otherwise [detailed instruction](#detailed-instruction) is probably what you should proceed to.

### Deb-based (Ubuntu, Debian, Mint..) TL;DR
Following has been tested on fresh Ubuntu 16.04 (64-bit) install.

**NOTE:** You should remove `zynaddsubfx ` (or similar) package before executing the last command if you have one installed.

	$ sudo apt-get install build-essential git ruby libtool libmxml-dev automake cmake libfftw3-dev libjack-jackd2-dev liblo-dev libz-dev libasound2-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev libcairo2-dev libfontconfig1-dev bison
	$ git clone https://github.com/zynaddsubfx/zyn-fusion-build
	$ cd zyn-fusion-build
	$ ruby build-linux.rb
	$ tar -jxvf zyn-fusion-linux-64bit-3.0.3-patch1-release.tar.bz2
	$ cd zyn-fusion
	$ sudo bash ./install-linux.sh


**NOTE:** If you don't use [JACK](http://jackaudio.org/) and use ALSA, you can run software with `zynaddsubfx -O alsa`. Details in `zynaddsubfx -h`.

The building process should result in LV2 and VST version of Zyn-Fusion as well as standalone synth.

### 'Detailed' instruction:
Everything below should be done in your terminal emulator as a normal user (not as root).

#### Dependencies

**NOTE:** if you have `libfltk1.x` (or similar package) installed, see [this issue](https://github.com/zynaddsubfx/zyn-fusion-build/issues/3).

First of all, you need to install dependencies of Zyn-Fusion.

##### Deb-based

Following was tested on fresh Ubuntu 16.04 (64-bit) install. Dependencies should suffice on other versions of Ubuntu and other deb-based distributions as well.

	$ sudo apt-get install build-essential git ruby libtool libmxml-dev automake cmake libfftw3-dev libjack-jackd2-dev liblo-dev libz-dev libasound2-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev libcairo2-dev libfontconfig1-dev bison python

##### Arch

Following was tested on fresh (2018-01-06) Arch Linux install. Dependencies should suffice on Arch derivatives.

Instead of last two packages other packages should be installed in some cases.

	$ sudo pacman -S gcc ruby python pkg-config git make cmake automake autoconf bison libtool mxml liblo zlib fftw jack2 alsa-lib cairo glu mesa

You might have some of these packages already installed.

[//]: # (TODO: other distributions)

#### Cloning the repository

To build the software, you need the build script, which is in this repository. To get, it `clone` the repository. After that, change your current directory to cloned repository's one.

	$ git clone https://github.com/zynaddsubfx/zyn-fusion-build
	$ cd zyn-fusion-build

#### Executing the build script

To execute the build script, which is written in Ruby programming language, execute the following. It will ask you for superuser password one or several times.

	$ ruby build-linux.rb

When finished, it should generate `demo` and `release` tarballs (archives) that contain Zyn-Fusion.
 
#### Installation
**NOTE:** You should remove `zynaddsubfx ` (or similar) package if you have one installed before executing those commands.

Unpack the tarball, change current directory to unpacked folder, execute `install-linux.sh` as a superuser, do what it asks for.

	$ tar -jxvf zyn-fusion-linux-64bit-3.0.3-patch1-release.tar.bz2
	$ cd zyn-fusion
	$ sudo bash ./install-linux.sh

#### Using Zyn-Fusion

You can use Zyn-Fusion in LV2-capable host, VST-capable host or run standalone version via:

	$ zynaddsubfx

**NOTE:** If you don't use [JACK](http://jackaudio.org/) and use ALSA, you can run software with `zynaddsubfx -O alsa`. Details in `zynaddsubfx -h`.