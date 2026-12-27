## Leica Camera Configuration for POCO F7 (onyx)

### How to?

Steps 3 and 4 are written for the root of your ROM workspace, the folder that contains `vendor/`. If your shell is already inside the clone, drop the `vendor/xiaomi/onyx-leicacamera/` prefix from every path below.

1. Add this line to your BoardConfig.mk
```
# Inherit from proprietary files for Leica Camera
-include vendor/xiaomi/onyx-leicacamera/BoardConfigVendor.mk
```
2. And this line to your device.mk
```
# Call the Leica Camera setup
$(call inherit-product-if-exists, vendor/xiaomi/onyx-leicacamera/onyx-leicacamera-vendor.mk)
```
3. Cherry-pick the device-tree commit that repairs the MiSyS watermark file modes at boot - without it the camera provider cannot read `/data/vendor/camera` and the Leica watermark and filter drop from the photo

<pre>
git -C device/xiaomi/onyx fetch https://github.com/Onyx-Odyssey/android_device_xiaomi_onyx <a href="https://github.com/Onyx-Odyssey/android_device_xiaomi_onyx/commit/8167cf100102d2acac2587ec3d87c59a2a409093">8167cf100102d2acac2587ec3d87c59a2a409093</a>
git -C device/xiaomi/onyx cherry-pick FETCH_HEAD
</pre>

4. Clone this repository to vendor/xiaomi/onyx-leicacamera, preferably with `--depth=1` to avoid having a big size locally clone
```sh
git clone --depth=1 -b lineage-23.2 https://gitlab.com/sachinbarange86/android_vendor_xiaomi_onyx-leicacamera vendor/xiaomi/onyx-leicacamera
```
5. Start building and enjoy!
