### Issue #1

找不到 ```./wifi_binary/mt_wifi.ko_3.18.45``` 的錯誤：

```
cp -fpR ./wifi_binary/mt_wifi.ko_3.18.45 /home/ubuntu/xvdf/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/linux-ramips_mt7688/mtk-sdk-wifi-2015-06-01/ipkg-ramips_24kec/mtk-sdk-wifi/lib/modules/3.18.45/mt_wifi.ko
cp: cannot stat './wifi_binary/mt_wifi.ko_3.18.45': No such file or directory
make[3]: *** [/home/ubuntu/xvdf/openwrt/bin/ramips/packages/linkit/mtk-sdk-wifi_2015-06-01-ade8b1b299cbd5748db1acf80dd3e9f567938371_ramips_24kec.ipk] Error 1
make[3]: Leaving directory `/home/ubuntu/xvdf/openwrt/feeds/linkit/mtk-sdk-wifi'
make[2]: *** [package/feeds/linkit/mtk-sdk-wifi/compile] Error 2
make[2]: Leaving directory `/home/ubuntu/xvdf/openwrt'
make[1]: *** [/home/ubuntu/xvdf/openwrt/staging_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/stamp/.package_compile] Error 2
make[1]: Leaving directory `/home/ubuntu/xvdf/openwrt'
make: *** [world] Error 2
```
參考官方 [issue 17](https://github.com/MediaTek-Labs/linkit-smart-7688-feed/issues/17)

## Issue 2

關於 ```libmraa``` 編譯時期的問題，可參考官方 [issue 33](https://github.com/MediaTek-Labs/linkit-smart-7688-feed/issues/33)