# Motorola Edge 40 Pro (rtwo) XPerience Local Manifest

## Sync

```bash
repo init -u https://github.com/TheXPerienceProject/Manifest -b xpe-21.0 --git-lfs
rm -rf .repo/local_manifests
git clone https://gitlab.com/vanadium-oss/sm8550/motorola/rtwo/xperience/manifest.git -b xpe-21.0 .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags --optimized-fetch --prune
```

## Build

```bash
source build/envsetup.sh
lunch xperience_rtwo-cp2a-userdebug
mka bacon
```
