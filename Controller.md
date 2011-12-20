* sources: https://github.com/Shden/Shden/tree/master/shc
* Pre-req:
 * GLib, http://ftp.gnome.org/pub/gnome/sources/glib/2.12/glib-2.12.12.tar.bz2 installation instructions: http://www.linuxfromscratch.org/blfs/view/6.3/general/glib2.html
* Build: make

## OpenWRT build

* Step-by-step manual: http://manoftoday.wordpress.com/2007/10/11/writing-and-compiling-a-simple-program-for-openwrt/
* Download OpenWRT SDK, http://downloads.openwrt.org
 * Tried: http://downloads.openwrt.org/backfire/10.03.1-rc6/x86_generic/OpenWrt-SDK-x86-for-Linux-i686-gcc-4.1.2_uClibc-0.9.30.1.tar.bz2
 * **Finally taken**: http://downloads.openwrt.org/whiterussian/0.9/OpenWrt-SDK-Linux-i686-1.tar.bz2
* Place it to the home dir.
* Install to home dir: ``tar xfj OpenWrt-SDK-Linux-i686-1.tar.bz2``
* Copy controller sources and MIPS makefile to the proper place in the SDK structure:
```
cd OpenWrt-SDK-Linux-i686-1/package/package
cp /home/den/Shden/shc/* . -r
cp /home/den/Shden/shc/mips/Makefile .
```
**TODO**: try create symlink instead of copying.
* MIPS build:
```
cd /home/den/Shden/shc/OpenWrt-SDK-Linux-i686-1
make clean
make V=99
```
* Deploy to ASUS:
```
cd /home/den/Shden/shc/OpenWrt-SDK-Linux-i686-1/bin/packages
scp controller_1_mipsel.ipk admin@192.168.1.1:
```
* Install on ASUS:
 * Terminal/ssl to ASUS as admin
 * Go root home dir
 * ``ipkg install controller_1_mipsel.ipk``
 * Test everything