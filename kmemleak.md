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

```
#!/bin/sh

MAX_SIZE=20000000
MON_FILE=./memleak_output_$(uname -n)
while true
do
    date >> $MON_FILE
    cat /proc/meminfo >> $MON_FILE
    echo "----------------------" >> $MON_FILE
    cat /proc/slabinfo >> $MON_FILE
    echo "----------------------" >> $MON_FILE
    ps -o pid,comm,stat,time,rss,vsz >> $MON_FILE
    echo "++++++++++++++++++++++" >> $MON_FILE
    fsize=`ls -l $MON_FILE | awk '{print $5}'`
    if [ $fsize -gt $MAX_SIZE ]; then
    	# upload file to TFTP server
        suffix=`cat /proc/uptime | cut -d" " -f1`
        mv $MON_FILE $MON_FILE.$suffix
        # upload to cloud
    fi

    # kmemleak
    kmemleak=/sys/kernel/debug/kmemleak
    [ -r $kmemleak ] && cat $kmemleak > /storage/kmemleak_$(uname -n).out

    sleep 300
done
```

* http://www.bo-yang.net/2015/03/30/debug-kernel-space-memory-leak