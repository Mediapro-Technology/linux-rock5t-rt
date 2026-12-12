# linux-rock5t-rt

PREEMPT_RT (real-time) Linux kernel packages for the **Radxa ROCK 5T** (RK3588) on Radxa OS (Debian 12 bookworm).

Forked from [radxa-pkg/linux-rk2410](https://github.com/radxa-pkg/linux-rk2410) and kept on Radxa's packaging layout, but built from the **mainline long-term kernel** instead of Rockchip's 6.1 BSP:

- Mainline has supported real-time since 6.12, and the ROCK 5T device tree since 6.17.
- Radxa's 6.1 BSP kernel can't enable `PREEMPT_RT` on arm64.

The target workload is an EtherCAT master on the board's second 2.5 GbE port.

| | |
|---|---|
| Kernel | kernel.org stable `linux-6.18.y`, pinned at `v6.18.67` (submodule `src`) |
| Config | `defconfig` + Radxa `radxa.config` (from `radxa-pkg/linux-rk2606`) + `rock5t-rt.config` |
| Real-time | `CONFIG_PREEMPT_RT=y`, `HZ=1000`, performance cpufreq governor |
| Packages | `linux-image-<ver>-rock5t-rt`, `linux-headers-<ver>-rock5t-rt`, meta `linux-image-rock-5t-rt` / `linux-headers-rock-5t-rt` |

## Status

Tested on one ROCK 5T, booting from eMMC with Radxa OS r7 and vendor U-Boot 2017.09-63.

**Works:**

- Boots, and `uname -v` shows `PREEMPT_RT`.
- eMMC root.
- Both RTL8125 ports (`r8169`).
- cpufreq.
- SSH and NetworkManager.

**Not working, or not in mainline:**

- Rockchip `rknpu` NPU driver.
- Bluetooth on the `13d3:3572` module.
- Radxa DKMS overlays (`radxa-overlays-dkms` is built for the 6.1 BSP).
- The `ttyFIQ0` serial console from the Radxa cmdline. The mainline UART is `ttyS2`.

## Install on the board

```sh
sudo dpkg -i linux-image-6.18.67-2-rock5t-rt_6.18.67-2_arm64.deb linux-image-rock-5t-rt_6.18.67-2_all.deb
# optional, for building out-of-tree modules on the board:
sudo dpkg -i linux-headers-6.18.67-2-rock5t-rt_6.18.67-2_arm64.deb linux-headers-rock-5t-rt_6.18.67-2_all.deb
```

`u-boot-menu` regenerates `/boot/extlinux/extlinux.conf`. The newest kernel becomes entry `l0` and the default. Older kernels stay in the menu.

Do not install `linux-libc-dev_*.deb` from the release. It would replace Debian's userspace headers.

**Have a fallback before rebooting.** Vendor U-Boot has `bootdelay=0` and no serial menu without a UART adapter. Two options:

- Keep the old kernel as default with `U_BOOT_DEFAULT="l1"` in `/etc/default/u-boot`, then run `sudo u-boot-update`.
- Prepare a USB stick or SD card with an `extlinux/extlinux.conf` that boots the old kernel with the eMMC root. U-Boot scans `usb0` and `mmc1` before the eMMC.

## Build

Radxa's documented build uses VS Code, a Dev Container and `make deb`; see the [ROCK 5T kernel docs](https://docs.radxa.com/en/rock5/rock5t/low-level-dev/build-system/kernel). Without the container, on an x86_64 Ubuntu host with `crossbuild-essential-arm64` and the build dependencies installed:

```sh
git clone --recurse-submodules https://github.com/gasil47/linux-rock5t-rt
cd linux-rock5t-rt
DEB_BUILD_OPTIONS='parallel=1' debuild --no-lintian --no-sign -b -d
```

Notes:

- `.github/local/Makefile.local` builds the kernel's host tools with the native `gcc`. Radxa's default runs arm64 tools under qemu binfmt. Linux 6.3 and later rebuilds the headers package's scripts for arm64 itself.
- On Ubuntu 26.04, the uutils `install` fails under `fakeroot` ("cannot create directory"). Put GNU `install` and `mkdir` first on the PATH, for example `debuild --prepend-path=<dir with install -> /usr/bin/gnuinstall, mkdir -> /usr/bin/gnumkdir>`.

## License

Kernel: GPL-2.0. Packaging: see `LICENSE` (from Radxa).
