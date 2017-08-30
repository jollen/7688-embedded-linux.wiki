## use kmemleak sysfs

修改：

```
build_dir/toolchain-mipsel_24kec+dsp_gcc-4.8-linaro_uClibc-0.9.33.2/linux/.config
```

或：

```
$ cd build_dir/toolchain-mipsel_24kec+dsp_gcc-4.8-linaro_uClibc-0.9.33.2/linux/
$ make menuconfig
```

## use simple test

* http://www.bo-yang.net/2015/03/30/debug-kernel-space-memory-leak