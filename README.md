# kernel-adaptation-simplified

Device-agnostic RPM packaging for Halium kernel adaptations (SailfishOS).
Builds the kernel, modules, boot.img and optionally vendor_boot.img/dtbo.img
from a device spec that only defines macros.

Add it to a device repo as a submodule at `kernel-adaptation-simplified/`:

    git submodule add https://github.com/HelloVolla/kernel-adaptation-simplified kernel-adaptation-simplified

## Device repo layout

    rpm/kernel-adaptation-<device>.spec   macros + %include of the .inc
    linux/                                kernel source (submodule)
    ramdisk-overlay/                      optional, appended to the unified boot ramdisk
    halium-boot-ramdisk.img               optional, replaces the unified boot ramdisk
    patches/apply-patches.sh + *.patch    optional, enabled with %apply_patches
    overlay/vendor-ramdisk-overlay/       optional, for vendor_boot builds
    <extra>_defconfig / *.config          config fragments referenced by the spec
    overlay/system/*                      files which will be copied to the buildroot.  Useful for dlkm partition images or other kernel specific out of build files

Build, locally or from a CI workflow:

    source kernel-adaptation-simplified/setup-env.sh
    rpmbuild --build-in-place --define 'debug_package %{nil}' --bb rpm/kernel-adaptation-<device>.spec --buildroot=$PWD/buildroot

## Spec macros

Required:

    device                          device codename, e.g. halium-algiz
    kernel_arch                     arm / arm64
    makeopts                        e.g. LLVM=1 LLVM_IAS=1
    kcflags                         e.g. "KCFLAGS="
    clangtriple / crosscompile / crosscompile32 / hostldflags
    defconfig                       make config target(s)
    deviceinfo_dtb                  dtb path under boot/dts/
    deviceinfo_kernel_cmdline
    deviceinfo_bootimg_header_version
    deviceinfo_bootimg_os_version / deviceinfo_bootimg_os_patch_level
    deviceinfo_flash_pagesize + deviceinfo_flash_offset_* (header <= 2)
    deviceinfo_flash_offset_dtb     header 2
    Version / Release

Optional (with defaults):

    rpm_device                      defaults to %{device}
    kernel_config                   config make targets, defaults to %{defconfig}
    kernel_config_fragments         config fragments (paths from the repo root) merged in order
                                    after kernel_config, e.g. ones kept in a module tree
    kernel_env                      shell assignments exported for every kernel make,
                                    e.g. KCONFIG_EXT_PREFIX=../modules/ (quote make references)
    kernel_image                    kernel binary name, defaults to Image.gz
    ramdisk                         prebuilt boot ramdisk file, skips the unified one
    ramdisk_directory               directory packed as the whole boot ramdisk, skips the unified one
    bootimg_name                    name of the boot image installed into /boot, defaults to boot.img
    source_directory                defaults to linux
    out_directory                   kernel object directory, defaults to %{source_directory}/out
    device_target_cpu               forces the rpm target arch, e.g. aarch64
    extra_config                    fragment copied into arch/<arch>/configs before make
    apply_patches                   run patches/apply-patches.sh
    build_Image / build_modules     default 1
    kernel_external_modules         out-of-tree module dirs (paths from the repo root), built in
                                    this order after the kernel, see "External modules"
    kernel_modules_list             file of .ko names, external modules not in it are dropped
    build_dtboimage                 needs deviceinfo_dtbo
    build_vendor_boot               header >= 3, needs overlay/vendor-ramdisk-overlay
    devicetrees                     extra dtbs to install into /boot
    deviceinfo_ramdisk_compression  gzip / lz4 (vendor_boot)
    deviceinfo_kernel_disable_modules  skip modules in the vendor ramdisk
    deviceinfo_flash_offset_second  defaults to 0x00000000
    deviceinfo_bootimg_partition_size  adds the avb hash footer when set
    deviceinfo_bootimg_append_vbmeta   defaults to false, appends ./vbmeta.img
    deviceinfo_append_dtb           true appends the dtb to the kernel image (header 0/1)
    deviceinfo_bootimg_prebuilt_dtb dtb file in the device repo used instead of deviceinfo_dtb
    deviceinfo_bootimg_has_init_boot_partition  true puts the ramdisk into init_boot.img (header >= 3)
    deviceinfo_prebuilt_dtbo        prebuilt dtbo image filename in the repository will be copied to /boot
    deviceinfo_init_boot_partition_size  defaults to 8388608
    deviceinfo_bootimg_qcdt / deviceinfo_halium_version / deviceinfo_rootfs_image_sector_size  passed to mkvendorboot.sh
    deviceinfo_bootimg_include_recovery  passed to mkvendorboot.sh to add a recovery initrd (set to true) 
                                    - ramdisk-recovery.img to be supplied by the device kernel package
    crossbuild                      OBS cross toolchain instead of makeopts/clang

Put device-specific build dependencies in the device spec. For example, a
device that sets `DTC_EXT=dtc` in `makeopts` to use the host dtc instead of the
one in the kernel tree needs `BuildRequires: dtc` in its own spec.

Boot images are signed with `./rsa4096_boot.pem` from the device repo root when
present.

## Boot ramdisk

`setup-env.sh` downloads the unified halium boot ramdisk (the dynparts release
of halium/initramfs-tools-halium) and exports it as `HALIUM_RAMDISK`. Device
specific content stays in the device repo: a `ramdisk-overlay/` directory is
packed as cpio and appended to the unified ramdisk (recompressed to
`deviceinfo_ramdisk_compression` when set), a committed
`halium-boot-ramdisk.img` replaces the unified base entirely, and the
`ramdisk` macro points at a fully prebuilt image. Devices that carry their
whole initramfs as a directory set `ramdisk_directory`, which is packed as
gzipped cpio and used as is.

## External modules

GKI devices build most of their drivers outside the kernel, in vendor
module trees that Android builds with kleaf. KAS builds them with plain
kbuild, the way the Android `build.sh` and the UBports build tools do, so
OBS needs nothing but the sources in the tarball. Add each tree as a
submodule and list the directories to build:

    linux/                          kernel source (submodule)
    out/                            kernel objects, set with out_directory
    kernel_device_modules-6.6/      vendor module trees (submodules)
    vendor/mediatek/kernel_modules/

    %define out_directory out
    %define kernel_config gki_defconfig
    %define kernel_config_fragments kernel_device_modules-6.6/arch/arm64/configs/mgk_64_k66_defconfig linux/arch/arm64/configs/halium.config
    %define kernel_env KCONFIG_EXT_PREFIX=../kernel_device_modules-6.6/ DEVICE_MODULES_PATH='$(srctree)/../kernel_device_modules-6.6'
    %define kernel_external_modules kernel_device_modules-6.6 vendor/mediatek/kernel_modules/gpu
    %define kernel_modules_list kernel-modules.list

- `out_directory` has to be next to `source_directory`. Each tree is built
  with `make -C <dir> M=<dir relative to the objects> KERNEL_SRC=... O=...`,
  and kbuild only finds the module sources when that relative path also
  works from the kernel source directory.
- Every tree needs the usual Android wrapper Makefile
  (`modules modules_install: $(MAKE) -C $(KERNEL_SRC) M=$(M) $@`).
  `OUT_DIR` points at the kernel objects, as in an Android kernel build.
- Trees are built in the listed order. A tree that sets its own
  `KBUILD_EXTRA_SYMBOLS` keeps it; the others get the Module.symvers of all
  trees before them.
- Modules go to `/lib/modules/<release>/extra/<dir with / as _>/`, and
  depmod runs once all trees are in. Module trees often build a driver for
  every chip they support; `kernel_modules_list` keeps the build to the
  modules the device ships, so depmod cannot pick a symbol from the wrong
  variant. Kernel modules are not filtered.
- With `build_vendor_boot`, the modules named in
  `overlay/vendor-ramdisk-overlay/lib/modules/modules.load` are copied into
  vendor_boot with their dependencies, built ones included.

SailfishOS (5.0 and 5.2) has clang 15 but no lld or pahole, so GKI kernels
link with GNU ld (`makeopts LLVM=1 LLVM_IAS=1 LD=ld.bfd HOSTLD=ld.bfd`, and no
`-fuse-ld=lld` in `hostldflags`). LTO, kCFI (clang >= 16) and BTF are then
turned off by Kconfig. That only matters if modules built elsewhere have to
load into this kernel. Module trees that force `-flto` or link prebuilt
objects with zstd compressed debug info cannot be built there: SailfishOS
binutils and llvm cannot read zstd sections. clang 15 also warns about some
printf formats newer clang accepts, `kcflags "KCFLAGS=-Wno-error=format"`
keeps that from failing `-Werror` trees.

## udev rules

Rules under `udev/` are installed into `/lib/udev/rules.d`.
`90-abm-udisks-ignore.rules` keeps udisks and `mount-sd@` away from the ABM
`abm_settings` partition, and from the SD partitions passed as `systempart=`
or `datapart=` when booted as an ABM guest. Standalone boots are unaffected.

## Bundled tools

`mkbootimg.py`, `mkdtboimg.py`, `avbtool.py` (AOSP external/avb android13-gsi), `mkvendorboot.sh` and the
GKI certification scripts under `gki/`. `setup-env.sh` fetches the android
prebuilt toolchains and exports `MKBOOTIMG_PATH`/`AVB_PATH`; when those are not
set the .inc falls back to the bundled copies.
