# Xiaomi AX3000E on ImmortalWrt

This fork adds the Xiaomi AX3000E (RN07) to [ImmortalWrt](https://github.com/immortalwrt/immortalwrt),
with and without Qualcomm NSS offload. The original ImmortalWrt README follows below this section.

## Branches

| Branch | What it is |
|---|---|
| `ax3000e` | ImmortalWrt with board support only: no NSS, Wi-Fi disabled. These are the two commits of the board's OpenWrt submission, with the flash patch adapted to ImmortalWrt's 6.18.66 kernel. |
| `ax3000e-nss` | ImmortalWrt merged with the NSS router build from [HaeImAlan/openwrt-ax3000e-nss](https://github.com/HaeImAlan/openwrt-ax3000e-nss) (branch `ax3000e-nss`), which is based on [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma). The switch uses the `yt921x-8021q` tagger, so `wan` is separate and NAT is offloaded. |

For a flat access point, and for the OpenWrt-based builds, see
[HaeImAlan/openwrt-ax3000e-nss](https://github.com/HaeImAlan/openwrt-ax3000e-nss).

## Hardware

- Qualcomm IPQ5018 (2x Cortex-A53, 1.0 GHz), 256 MB RAM
- 64 MB SPI-NAND (FORESEE F35UQA512M)
- 4x 1 Gbit/s through a Motorcomm YT9215S switch
- IPQ5018 2.4 GHz 2x2 and QCN6122 5 GHz 2x2, 802.11ax

The case numbers the ports 1-4 and marks none as WAN; the vendor firmware picks the WAN port at
runtime. Here port 1 is `wan` and ports 2-4 are `lan2`-`lan4`.

## What is specific to this board

- The CPU link runs at 1000BASE-X, not the vendor's 2500BASE-X. At 2500BASE-X the switch drops
  part of the bursts the CPU sends towards a 1G port.
- MDC runs at 3.125 MHz, within the YT9215S limit of 4 MHz.
- MACs follow the vendor firmware: LAN from `0:art` offset 0x6, WAN from offset 0x0 (the label MAC).
- The NAND uses 4-bit ECC, set in the DTS, as the vendor bootloader writes it.
- The vendor bootloader boots `rootfs` or `rootfs_1` depending on U-Boot environment flags.
  bootcount confirms the booted bank, and sysupgrade writes `rootfs`.

## What `ax3000e-nss` changes compared with ImmortalWrt

- The NSS stack and its feed from kuncy7's tree, and the `yt921x-8021q` tagger.
- ImmortalWrt's ath11k memory-leak workaround (984) and the NSS tree's RX fragment caches (999-993)
  fix the same leak. Here the fragment caches apply in the NSS 256 MB profile, and ImmortalWrt's
  workaround everywhere else.
- No USB support and no `automount`. The board has no USB port, and 256 MB is tight.

## Tested

The `ax3000e-nss` image on one unit: it boots, NSS comes up, both radios load, and the ports and
MACs are right. Wi-Fi upload to a wired host reached about 900 Mbit/s (with PAUSE off, see below).
Routing was measured on the OpenWrt-based build of the same code: 935 Mbit/s up and 898 Mbit/s
down, Wi-Fi to WAN, router CPU at 1-7%. Not yet measured on this image.

## Building

As for ImmortalWrt: `./scripts/feeds update -a && ./scripts/feeds install -a`, then in
`make menuconfig` choose target `qualcommax`, subtarget `ipq50xx`, profile **Xiaomi AX3000E**. On
`ax3000e-nss` also set `nss-tools-dwmac` to `<*>`, and leave out `usteer`: it does not build
with libpcap 1.11.1.

## Installing

From the stock firmware:

1. Get SSH access, for example with [xmir-patcher](https://github.com/openwrt-xiaomi/xmir-patcher).
2. Write `...-squashfs-factory.ubi` to the bank that is not running. With `flag_boot_rootfs=0` that is
   `rootfs_1`: `ubiformat /dev/mtdX -y -f <image>`, where mtdX is `rootfs_1` in `/proc/mtd`.
3. Boot that bank once, and the image confirms the boot:

   ```
   nvram set flag_boot_rootfs=1
   nvram set flag_last_success=0
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram set flag_ota_reboot=1
   nvram unset flag_boot_success
   nvram commit
   reboot
   ```

For later upgrades, run `sysupgrade` in the foreground. Check first that `/etc/fw_env.config`
exists; without it the upgrade cannot switch the boot bank.

## Known issues

- **ImmortalWrt starts an open Wi-Fi network** (on `ax3000e-nss`; `ax3000e` has its radios disabled). A fresh install brings up an SSID named
  `ImmortalWrt` on both bands with no password, bridged to the LAN, and root has no password.
  Anyone in range can log in as root. Set a root password and Wi-Fi keys first, or disable the
  radios.
- **256 MB is tight.** This image leaves about 16-23 MB available, less than the OpenWrt-based
  build (20-35 MB).
- **PAUSE frames.** If a wired device sends Ethernet PAUSE frames (some USB adapters do), the switch
  drops traffic towards that port and uploads collapse. Turning PAUSE off on that port fixes it.
  This needs the full `ethtool`: `ethtool -A <port> autoneg off rx off tx off`.
- One unexplained reset was seen once, shortly after the first boot of a build. It did not repeat.

## Credits

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt), the base.
- [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma) and its NSS feed, and Julius
  Bairaktaris's work it descends from.
- Anton ([ExtremeBoy](https://github.com/ExtremeBoy)): the `yt921x-8021q` tagger
  ([kuncy7/openwrt-nss-edma#72](https://github.com/kuncy7/openwrt-nss-edma/pull/72)).
- Georg Seema: the ath11k RX fragment-cache patch.

Parts of this work and this README were written with an AI coding assistant (Claude) and tested on
the hardware.

---

<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="logo" width="200" height="200" align="right">

# Project ImmortalWrt

ImmortalWrt is a fork of [OpenWrt](https://openwrt.org), with more packages ported, more devices supported, default optimized profiles and localization modifications for mainland China users.<br/>
Compared to upstream, we allow to use (non-upstreamable) modifications/hacks to provide better feature/performance/support.

Default login address: http://192.168.1.1 or http://immortalwrt.lan, username: __root__, password: _none_.

## Download
Built firmware images are available for many architectures and come with a package selection to be used as WiFi home router. To quickly find a factory image usable to migrate from a vendor stock firmware to ImmortalWrt, try the *Firmware Selector*.

- [ImmortalWrt Firmware Selector](https://firmware-selector.immortalwrt.org/)

If your device is supported, please follow the **Info** link to see install instructions or consult the support resources listed below.

## Development
To build your own firmware you need a GNU/Linux, BSD or macOS system (case sensitive filesystem required). Cygwin is unsupported because of the lack of a case sensitive file system.<br/>

  ### Requirements
  To build with this project, Debian 11 is preferred. And you need use the CPU based on AMD64 architecture, with at least 4GB RAM and 25 GB available disk space. Make sure the __Internet__ is accessible.

  The following tools are needed to compile ImmortalWrt, the package names vary between distributions.

  - Here is an example for Debian/Ubuntu users:<br/>
    - Method 1:
      <details>
        <summary>Setup dependencies via APT</summary>

        ```bash
        sudo apt update -y
        sudo apt full-upgrade -y
        sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
          bzip2 ccache clang cmake cpio curl device-tree-compiler ecj fastjar flex gawk gettext gcc-multilib \
          g++-multilib git gnutls-dev gperf haveged help2man intltool lib32gcc-s1 libc6-dev-i386 libelf-dev \
          libglib2.0-dev libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses-dev libpython3-dev \
          libreadline-dev libssl-dev libtool libyaml-dev libz-dev lld llvm lrzsz mkisofs msmtp nano \
          ninja-build p7zip p7zip-full patch pkgconf python3 python3-pip python3-ply python3-docutils \
          python3-pyelftools qemu-utils re2c rsync scons squashfs-tools subversion swig texinfo uglifyjs \
          upx-ucl unzip vim wget xmlto xxd zlib1g-dev zstd
        ```
      </details>
    - Method 2:
      ```bash
      sudo bash -c 'bash <(curl -s https://build-scripts.immortalwrt.org/init_build_environment.sh)'
      ```

  Note:
  - Do everything as an unprivileged user, not root, without sudo.
  - Using CPUs based on other architectures should be fine to compile ImmortalWrt, but more hacks are needed - No warranty at all.
  - You must __not__ have spaces or non-ascii characters in PATH or in the work folders on the drive.
  - If you're using Windows Subsystem for Linux (or WSL), removing Windows folders from PATH is required, please see [Build system setup WSL](https://openwrt.org/docs/guide-developer/build-system/wsl) documentation.
  - Using macOS as the host build OS is __not__ recommended. No warranty at all. You can get tips from [Build system setup macOS](https://openwrt.org/docs/guide-developer/build-system/buildroot.exigence.macosx) documentation.
  - For more details, please see [Build system setup](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem) documentation.

  ### Quickstart
  1. Run `git clone -b <branch> --single-branch --filter=blob:none https://github.com/immortalwrt/immortalwrt` to clone the source code.
  2. Run `cd immortalwrt` to enter source directory.
  3. Run `./scripts/feeds update -a` to obtain all the latest package definitions defined in feeds.conf / feeds.conf.default
  4. Run `./scripts/feeds install -a` to install symlinks for all obtained packages into package/feeds/
  5. Run `make menuconfig` to select your preferred configuration for the toolchain, target system & firmware packages.
  6. Run `make` to build your firmware. This will download all sources, build the cross-compile toolchain and then cross-compile the GNU/Linux kernel & all chosen applications for your target system.

  ### Related Repositories
  The main repository uses multiple sub-repositories to manage packages of different categories. All packages are installed via the OpenWrt package manager called opkg. If you're looking to develop the web interface or port packages to ImmortalWrt, please find the fitting repository below.
  - [LuCI Web Interface](https://github.com/immortalwrt/luci): Modern and modular interface to control the device via a web browser.
  - [ImmortalWrt Packages](https://github.com/immortalwrt/packages): Community repository of ported packages.
  - [OpenWrt Routing](https://github.com/openwrt/routing): Packages specifically focused on (mesh) routing.
  - [OpenWrt Video](https://github.com/openwrt/video): Packages specifically focused on display servers and clients (Xorg and Wayland).

## Support Information
For a list of supported devices see the [OpenWrt Hardware Database](https://openwrt.org/supported_devices)
  ### Documentation
  - [Quick Start Guide](https://openwrt.org/docs/guide-quick-start/start)
  - [User Guide](https://openwrt.org/docs/guide-user/start)
  - [Developer Documentation](https://openwrt.org/docs/guide-developer/start)
  - [Technical Reference](https://openwrt.org/docs/techref/start)

  ### Support Community
  - Support Chat: group [@ctcgfw_openwrt_discuss](https://t.me/ctcgfw_openwrt_discuss) on [Telegram](https://telegram.org/).
  - Support Chat: group [#immortalwrt](https://matrix.to/#/#immortalwrt:matrix.org) on [Matrix](https://matrix.org/).

## License
ImmortalWrt is licensed under [GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html).

## Acknowledgements
<table>
  <tr>
    <td><a href="https://dlercloud.com/"><img src="https://user-images.githubusercontent.com/22235437/111103249-f9ec6e00-8588-11eb-9bfc-67cc55574555.png" width="183" height="52" border="0" alt="Dler Cloud"></a></td>
    <td><a href="https://www.jetbrains.com/"><img src="https://resources.jetbrains.com/storage/products/company/brand/logos/jb_square.png" width="120" height="120" border="0" alt="JetBrains Black Box Logo logo"></a></td>
    <td><a href="https://sourceforge.net/"><img src="https://sourceforge.net/sflogo.php?type=17&group_id=3663829" alt="SourceForge" width=200></a></td>
  </tr>
</table>
