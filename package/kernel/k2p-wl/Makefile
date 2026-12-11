include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=k2p-wl-experimental
PKG_RELEASE:=1
PKG_BUILD_DIR:=$(KERNEL_BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define KernelPackage/k2p-wl-experimental
  SUBMENU:=Wireless Drivers
  TITLE:=Experimental BCM47189 vendor wl ABI shim
  DEPENDS:=@TARGET_bcm53xx +wifi-scripts
  FILES:=$(PKG_BUILD_DIR)/work/wl.ko
endef

define KernelPackage/k2p-wl-experimental/description
  Experimental Archer C1200 v2 compatibility shim. Requires a separately
  obtained Archer C1200 v2 GPL SDK via K2P_WL_SDK; hardware unverified.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/src $(PKG_BUILD_DIR)/work
	$(CP) ./src/. $(PKG_BUILD_DIR)/src/
endef

define Build/Compile
	@test -n "$(K2P_WL_SDK)" && test -f "$(K2P_WL_SDK)/src/wl/linux/wl_apsta.o" || \
		{ echo 'Set K2P_WL_SDK to the extracted Archer SDK main directory'; exit 1; }
	@echo '5e5393f59494a8e43360fc367424fd6ced799d3d9312a34f7dde7b180945bab1  $(K2P_WL_SDK)/src/wl/linux/wl_apsta.o' | sha256sum -c -
	GPL="$(K2P_WL_SDK)" OPENWRT="$(TOPDIR)" SRC="$(PKG_BUILD_DIR)/src" \
		W="$(PKG_BUILD_DIR)/work" bash $(PKG_BUILD_DIR)/src/build.sh clean
	$(CP) $(PKG_BUILD_DIR)/work/Module.symvers $(PKG_BUILD_DIR)/Module.symvers
endef

define KernelPackage/k2p-wl-experimental/install
	@test -n "$(K2P_WL_ROOTFS)" && test -f "$(K2P_WL_ROOTFS)/bin/eapd" || \
		{ echo 'Set K2P_WL_ROOTFS to the verified Archer SDK rootfs'; exit 1; }
	$(INSTALL_DIR) $(1)/usr/libexec/wl $(1)/etc/init.d $(1)/etc/uci-defaults
	$(INSTALL_DIR) $(1)/usr/local/wl/bin $(1)/usr/local/wl/lib $(1)/lib
	$(INSTALL_BIN) ./src/wl-driver.uc $(1)/usr/libexec/wl/wl-driver.uc
	$(INSTALL_BIN) ./src/mac80211-multi.uc $(1)/usr/libexec/wl/mac80211-multi.uc
	$(INSTALL_BIN) ./src/init/wl-guard $(1)/etc/init.d/wl-guard
	$(INSTALL_BIN) ./src/init/k2p-wl-setup $(1)/etc/uci-defaults/98-k2p-wl
	$(INSTALL_BIN) $(K2P_WL_ROOTFS)/usr/sbin/wl $(K2P_WL_ROOTFS)/usr/sbin/nas $(K2P_WL_ROOTFS)/usr/sbin/nvram $(K2P_WL_ROOTFS)/bin/eapd $(1)/usr/local/wl/bin/
	$(CP) $(K2P_WL_ROOTFS)/lib/libc.so.0 $(K2P_WL_ROOTFS)/lib/libgcc_s.so.1 $(K2P_WL_ROOTFS)/lib/librt.so.0 $(K2P_WL_ROOTFS)/lib/libpthread.so.0 $(K2P_WL_ROOTFS)/lib/libdl.so.0 $(K2P_WL_ROOTFS)/lib/libm.so.0 $(1)/usr/local/wl/lib/
	$(CP) $(K2P_WL_ROOTFS)/usr/lib/libshared.so $(K2P_WL_ROOTFS)/usr/lib/libnvram.so $(K2P_WL_ROOTFS)/usr/lib/libbcmcrypto.so $(1)/usr/local/wl/lib/
	$(INSTALL_BIN) $(K2P_WL_ROOTFS)/lib/ld-uClibc.so.0 $(1)/lib/ld-uClibc.so.0
	ln -s /lib/modules/$(LINUX_VERSION)/wl.ko $(1)/usr/local/wl/wl.ko
endef

$(eval $(call KernelPackage,k2p-wl-experimental))
