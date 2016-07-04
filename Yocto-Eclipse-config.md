# Configure Eclipse for cross-compile with Yocto SDK

Install the Eclipse `Yocto Project ADT` plug-in. The plug-in works only with Eclipse Luna at the moment.

Under `Window > Preferences > Tocto Project ADT -> Cross Compiler Options`, select `Standalone pre-built toolchain` and set the two following locations (adjust the locations according to the SDK installation location):

* Toolchain Root location: `/opt/poky/2.1+snapshot/`
* Sysroot Location: `/opt/poky/2.1+snapshot/sysroots`