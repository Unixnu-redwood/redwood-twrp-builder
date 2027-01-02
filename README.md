# redwood-twrp-builder

CI-only GitHub Actions builder for **TWRP (`twrp-16.0`)** on **Xiaomi POCO X5 Pro 5G / Redmi Note 12 Pro Speed (`redwood`)**.

- Contains **only** the GitHub Actions workflow and this README — no device tree fork, no binaries, no secrets.
- Clones the TWRP device tree externally at build time (default: [`sileshn/android_device_xiaomi_redwood-twrp`](https://github.com/sileshn/android_device_xiaomi_redwood-twrp), branch `twrp-16.0`).
- Runs on **public** `ubuntu-24.04` runners (**4 vCPU / 16 GiB RAM**).

## How to Build Recovery (`vendor_ramdisk.img`)

1. *(Optional)* Add `TG_BOT_TOKEN` and `TG_CHAT_ID` under **Settings → Secrets and variables → Actions** to receive live build progress messages and finished images in Telegram.
2. Go to **Actions → Build TWRP (redwood) → Run workflow**.
3. Configure inputs (defaults work out of the box):
   - `device_tree_url`: TWRP device tree repo URL (default: `https://github.com/sileshn/android_device_xiaomi_redwood-twrp.git`)
   - `device_tree_branch`: Branch/tag to clone (default: `twrp-16.0`)
   - `vendor_boot_url` *(optional)*: Direct URL to your installed ROM's `vendor_boot.img` — if provided, the workflow also runs `tools/mktwrp.py` to output a flashable **`twrp-vendor_boot.img`** in the same run
   - `android_release`, `security_patch`, `vendor_security_patch` *(optional)*: `mktwrp.py` overrides (`--release`, `--patch`, `--vendor-patch`) when `vendor_boot_url` is set — see **How to Get ROM Props** below
   - `upload_release` *(default: `false`)*: Publish the built image(s) as a GitHub Release tagged `twrp-16.0-<run_number>-<tree_sha>`
   - `use_ccache` *(default: `true`)*: Keep a persistent 3 GiB `ccache` across runs to speed up rebuilds (saved even if a build fails)
4. Click **Run workflow**. The pipeline runs automatically:
   - **Pre-flight check:** clones the device tree, checks required files (`AndroidProducts.mk`, `BoardConfig.mk`, `twrp_redwood.mk`, `recovery.fstab`, `vendorsetup.sh`, `patches/apply.sh`, `tools/mktwrp.py`), and syntax-checks scripts
   - **Sync & build:** syncs `twrp-16.0`, applies device-tree patches, configures swap/memory limits, compiles `vendorramdisk` (`-j3`), and verifies ramdisk contents and shared libraries
   - **Outputs:**
     - **GitHub Actions Artifacts:** `twrp-redwood-vendor_ramdisk` (and `twrp-redwood-vendor_boot` if `vendor_boot_url` was set; failure logs are uploaded automatically if a build fails)
     - **Telegram** *(if configured)* and/or **GitHub Release** *(if `upload_release` is `true`)*

You only need to run the full TWRP build when you want a newer TWRP / device tree commit. For ROM updates, keep the built `vendor_ramdisk.img` artifact and use the fast patcher below.


## How to Patch `vendor_boot.img` (`~30s`)

After `Build TWRP (redwood)` has produced `vendor_ramdisk.img` once, you do **not** need to rebuild TWRP after every ROM update:

1. **Get your ROM's props** (see commands below) if your ROM's `vendor_boot.img` does not contain `prop.default`.
2. **Get a direct download link** to your installed ROM's stock `vendor_boot.img` (or extract it from your phone with the command below and upload it somewhere with a direct link).
3. Go to **Actions → Patch vendor_boot.img (mktwrp) → Run workflow**.
4. Fill in the inputs:
   - `vendor_boot_url` *(required)*: Direct URL to your installed ROM's `vendor_boot.img`
   - `android_release`: Output of `ro.build.version.release` (e.g. `17`)
   - `security_patch`: Output of `ro.build.version.security_patch` (e.g. `2026-12-05`)
   - `vendor_security_patch`: Output of `ro.vendor.build.security_patch` (e.g. `2026-12-05`)
   - `vendor_ramdisk_url` *(optional)*: Direct URL to a prebuilt `vendor_ramdisk.img` (leave blank to reuse the latest successful `Build TWRP (redwood)` artifact)
   - `run_id` *(optional)*: Specific `Build TWRP (redwood)` run ID to pull `vendor_ramdisk.img` from
5. Wait ~30 seconds. Download **`twrp-vendor_boot.img`** from:
   - **GitHub Actions Artifacts** (`twrp-redwood-vendor_boot`), **or**
   - **Telegram** (sent in 2 parts when >50 MB — reassemble before flashing):
     ```bash
     cat twrp-vendor_boot.img.part* > twrp-vendor_boot.img
     ```

## How to Get ROM Props

### On the phone (Termux / terminal app)

```sh
getprop ro.build.version.release
getprop ro.build.version.security_patch
getprop ro.vendor.build.security_patch
```

### From a PC (ADB)

```bash
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.security_patch
adb shell getprop ro.vendor.build.security_patch
```

Or all three at once:

```bash
adb shell 'echo "android_release=$(getprop ro.build.version.release)"; echo "security_patch=$(getprop ro.build.version.security_patch)"; echo "vendor_security_patch=$(getprop ro.vendor.build.security_patch)"'
```

## How to Extract Stock `vendor_boot.img` (Rooted Phone / TWRP)

Always keep a backup of your stock `vendor_boot.img` before flashing:

```sh
su -c 'SLOT=$(getprop ro.boot.slot_suffix); dd if=/dev/block/by-name/vendor_boot${SLOT} of=/sdcard/vendor_boot.img bs=4M && ls -lh /sdcard/vendor_boot.img'
```

*(In TWRP ADB shell you are already root, so you can drop `su -c '...'`.)*

## How to Flash

`redwood` has **no** separate `recovery` partition — recovery lives inside `vendor_boot`.

```bash
# 1. Reboot to bootloader
adb reboot bootloader

# 2. Check your active slot (a or b)
fastboot getvar current-slot

# 3. Flash ONLY the active slot (replace _a with _b if current-slot is b)
fastboot flash vendor_boot_a twrp-vendor_boot.img

# 4. Boot into TWRP recovery
fastboot reboot recovery
```

Notes:
- **`fastboot boot twrp-vendor_boot.img` will NOT work** because `vendor_boot` v3 has no kernel (`TARGET_NO_KERNEL=true`) — it must be flashed to `vendor_boot_<slot>`.
- Do **not** flash `vendor_ramdisk.img` directly; always merge it into your installed ROM's `vendor_boot.img` using `Patch vendor_boot.img (mktwrp)`.
- Always back up your stock `vendor_boot.img` first so you can restore it anytime with `fastboot flash vendor_boot_<slot> vendor_boot.img`.
- After flashing a ROM update with a different kernel or security patch date, re-run **Patch vendor_boot.img (mktwrp)** (`~30s`) and flash the new `twrp-vendor_boot.img`.

