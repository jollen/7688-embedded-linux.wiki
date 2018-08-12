## Install SDK

```
$ wget https://www.moko365.com/misc/mt7688sdk-Linux-x86_64.tar.bz2
$ tar jxvf mt7688sdk-Linux-x86_64.tar.bz2
$ cd mt7688sdk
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