# android_kernel_samsung_a56x

Kernel source for the Samsung Galaxy A56 5G (SM-A566B),
Linux 6.6, built from source with Samsung's Kleaf/Bazel workspace.

## Layout

| Path | What it is |
| --- | --- |
| `common/` | The kernel source (6.6.102, Android common + Samsung changes) |
| `exynos/` | Samsung's Exynos device/SoC workspace (Kleaf targets, defconfigs, DTs, modules) |
| `build/kernel`, `build/bazel_common_rules` | Kleaf build system |
| `kernel/configs` | Kernel config fragments |
| `MODULE.bazel`, `WORKSPACE`, `tools/bazel`, `*.bazelrc` | Symlinks into `build/` and `exynos/` that Kleaf expects at the root |
| `.find-ignore` | Empty file: tells Soong to skip this directory when it sits in an Android tree |

Not in this repo (supplied by the local manifest in the device tree, ~30 pinned AOSP
projects): `external/`, `prebuilts/` (clang, rust, build-tools, ...), `common-modules/`,
`tools/mkbootimg/`. They are listed in `.gitignore`.

## Requirements

This repo does not build on its own. The pinned AOSP projects listed above
(`prebuilts/`, `external/`, `common-modules/`, `tools/mkbootimg/`) come from the local
manifest in the device tree, so you need:

- **Device tree:** [android_device_samsung_a56x](https://github.com/313hy05u53r3551/android_device_samsung_a56x/tree/lineage-24.0) (branch `lineage-24.0`)
- A LineageOS 24 source tree that the device tree is checked out into
- About 10 GB free for this repo plus the nested projects, and a Linux x86_64 host

## Building the kernel

1. Copy `a56x.local_manifest.xml` from the device tree into
   `.repo/local_manifests/` of your Lineage tree and run `repo sync`. This checks
   this repo out as `kernel/samsung/a56x` and fetches the nested projects.

2. Build:

   ```bash
   cd kernel/samsung/a56x
   tools/bazel run --config=mx8855_userdebug //exynos/device/mx/mx8855:a56x_lineage_dist
   ```

3. Output is in `out/a56x/dist/`: `Image`, `dtbo.img`, `s5e8855.dtb` and the kernel
   modules (`*.ko`).

Notes:
- The Image differs on every build (per-build module signing certificate), so always
  use the Image and modules from the same run.
- The device tree's `build-kernel.sh` runs this same command and copies the result
  into the Android build for you.

## License

The kernel is licensed under GPL-2.0. See [COPYING](common/COPYING). Samsung's files under `exynos/` and the Kleaf
files keep their own headers and licenses. For the upstream kernel readme see
[common/README](common/README).
