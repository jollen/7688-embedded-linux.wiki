Welcome to the 7688-embedded-linux wiki!

# Sheet Cheet

## Download firmware

* https://docs.labs.mediatek.com/resource/linkit-smart-7688/en/downloads

## Build kernel module

1. Put kernel modules to source tree

2. Build new openwrt image

3. Copy kernel module packages under bin/ramips/packages/base/  to 7688

4. Install kernel module packages:

```
# opkg install kmod*.ipk
```