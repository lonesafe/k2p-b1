# K2P B1 experimental bring-up

The `phicomm_k2p-b1` profile produces a persistent TRX and a RAM-boot image.
The device owner reports successfully flashing and booting the persistent TRX
and using both Wi-Fi bands. The stock NVRAM assigns switch ports 0-3 to LAN and port 4
to WAN. The DTS labels follow that mapping, but the numbering of the physical
LAN sockets is unverified. The stock configuration uses CPU port 8 for LAN
and CPU port 5 for WAN. The experimental DTS exposes both, and a board-specific
DSA patch assigns ports 0--3 to CPU 8 and port 4 to CPU 5. b53's handling of
both CPU ports and the complete packet path remain unverified on hardware.
Do not install the RAM image to flash or assume CFE boot compatibility.

The profile excludes b43. The Archer project reports that probing the second
SoC D11 core with b43 can hang that device; K2P behavior is untested. Do not
RAM-boot without serial recovery.
Archer shim sources are staged in `package/kernel/k2p-wl/`, with an
experimental kernel package requiring the SDK via `K2P_WL_SDK` and its stock
rootfs via `K2P_WL_ROOTFS`. The module, vendor userspace, netifd dispatcher and
disabled radio defaults were compiled into the initramfs image. This only
verifies compilation and image contents. The owner reports both radios work;
WAN/LAN isolation, throughput, recovery and endurance have not been separately
documented. Wi-Fi defaults disabled and requires a configured country and WPA2 key.
The staged shim only searches the MTD partition named `nvram`, and fails
module initialization if no plausible FLSH header is found. This avoids
silently choosing `nvram_backup`, but does not verify the NVRAM CRC or prove
that K2P radio calibration fields are correct.
Flash partitions, NVRAM source selection, GPIOs, calibration and MAC addresses
must be validated on K2P B1 before producing any persistent firmware.

Configuration seed: `k2p-b1.seed`. OpenWrt 25.12 commit at checkout: d71f610.

The SDK archive SHA-256 is
`01114eb1b888fa71115ecdca23d9fa74eaa325adcde6282afe6cc7af2e3e4a3b`;
the `wl_apsta.o` SHA-256 is
`5e5393f59494a8e43360fc367424fd6ced799d3d9312a34f7dde7b180945bab1`.
The previous initramfs TRX used only CPU port 5 and must not be used as a
stock-topology test. The new image compiled successfully; its embedded DTB
contains both CPU ports and SHA-256 is
`a962d76ab90f35e66dad82c50aa034db4895ff6d94edf808d4aeb4f0d9ab0449`.
That hash refers to an earlier RAM image; the current build also contains the
partition patch, LuCI and the `iwinfo` wl backend.

The persistent SquashFS TRX produced on 2026-12-11 is 8,851,456 bytes with
SHA-256 `676f7b9fa2668feb759356609230f8c455d3a05fbe2e846fc41885ae3b41e5f0`.
`otrx check` validates the TRX format and its contents include LuCI and the
wireless package. The owner reports successful boot and both Wi-Fi bands;
individual port, isolation and recovery testing has not been documented.
The K2P-specific parser uses boundaries inferred from stock MTD sizes and the
vendor kernel layout; it marks boot, data, factory, dev_info, nvram_backup and
nvram read-only and checks 16 MiB geometry and TRX magic at 0x40000. This does
not validate the writer in stock firmware/CFE and cannot guarantee recovery.

## Source attribution and rebuilding

The wireless ABI shim, userspace dispatcher and iwinfo patch are adapted from
[Vygis1/archer-c1200-v2-openwrt](https://github.com/Vygis1/archer-c1200-v2-openwrt)
at commit `511e3a7`, licensed GPL-2.0; see
`package/kernel/k2p-wl/LICENSE`. The proprietary wireless object and userspace
are not included in the Git source tree. The SDK archive is available from
[TP-Link](https://static.tp-link.com/resources/gpl/Archer_C1200v2_GPL.tar.gz).

On a Linux OpenWrt build host, extract that archive and set `K2P_WL_SDK` to
its `c1200v2_us/boards/model_brcm_bcm470x/sdk/linux-2.6.36-router-9.10.178.50/main`
directory and `K2P_WL_ROOTFS` to its
`c1200v2_us/boards/model_brcm_bcm470x/image/c1200v2_us/rootfs` directory.
Export both variables, run `./scripts/feeds update -a` and
`./scripts/feeds install -a`, copy `k2p-b1.seed` to `.config`, then run
`make defconfig` and `make -j$(nproc)`. Verify the SDK hashes above first.
