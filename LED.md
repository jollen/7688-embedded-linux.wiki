## Test case

關閉 WiFi status LED 燈：

```
cd /sys/class/leds/
cd mediatek\:orange\:wifi/
echo "0" > brightness 
```

## Source code

原始碼位於 ```./build_dir/target-mipsel_
24kec+dsp_uClibc-0.9.33.2/linux-ramips_mt7688/linux-3.18.36/drivers/leds/leds-gpio.
c
```