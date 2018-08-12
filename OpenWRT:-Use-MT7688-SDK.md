## Prerequisite

* Use Ubuntu 14.04 (x86_64) or Ubuntu 16.04 (x86_64)
* Install build packages.

```
$ sudo apt-get install subversion build-essential gcc-multilib g++-multilib
```

## Install SDK

```
$ wget https://www.moko365.com/misc/mt7688sdk-Linux-x86_64.tar.bz2
$ tar jxvf mt7688sdk-Linux-x86_64.tar.bz2
```

## How to Use

```
$ cd mt7688sdk
$ make
```

The `cdata.ko` module can be found via the `find` command.

```
$ find ./ -name "cdata.ko" -print
./staging_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/root-ramips/lib/modules/3.18.23/cdata.ko
./build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/linux-ramips_mt7688/cdata/ipkg-ramips_24kec/kmod-cdata/lib/modules/3.18.23/cdata.ko
./build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/linux-ramips_mt7688/cdata/cdata.ko
```

## Linkit 7688 Pinout

* https://labs.mediatek.com/en/blog/mediatek-linkit-smart-7688-and-mediatek-linkit-smart-7688-duo-which-one-is-right-for-my-project