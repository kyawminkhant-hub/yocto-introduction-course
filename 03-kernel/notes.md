## 1. Get the right source

- Which kernel tree does a Raspberry Pi 4 need — **mainline** or the **vendor/downstream** tree? Why? _(Lesson slide: "Which kernel? Mainline vs vendor".)_

  For the Raspberry Pi 4, we can use the Raspberry Pi downstream (`raspberrypi/linux`) kernel tree, which includes Raspberry Pi-specific drivers, patches, and Device Tree support. Some of these changes may not yet be available in the corresponding mainline kernel version.

* Check out branch + commit: `rpi-6.18.y` — `ba32401d1a42` `configs: Enable Smart Battery System support`

## 2. Configure it for _this_ board

- There is a ready-made baseline config for the Pi 4 / Zero 2 W in `arch/arm64/configs/`. Which file is it, and what does `make <that>` actually produce?

**Config**: `bcm2711_defconfig`


```shell
make bcm2711_defconfig
```

**It generates the configuration file (`.config`) for a 64-bit Pi 4 / Zero 2 W  build.** It does not compile the kernel yet.

Verify and check selected architecture and platform options:

```shell
grep -E 'CONFIG_ARM64=|CONFIG_ARCH_BCM2835=' .config
CONFIG_ARM64=y
CONFIG_ARCH_BCM2835=y
```

## 3. Make it identifiably **yours** 🔑

To adjust `LOCALVERSION`, change the following line in `.config`:

```shell
CONFIG_LOCALVERSION="-v8-kyawminkhant"
```

```shell
make prepare
```

```shell
make -s kernelrelease
6.18.70-v8-kyawminkhant+
```

On booted board,

```shell
uname -r
6.18.70-v8-kyawminkhant+
```

## 4. Cross-compile

- Your laptop is x86; the Pi is arm64. Which **two variables** must `make` know about, and what are their values? _(Lesson slide: "Compiling: cross-compiling for the RPi4".)_

  **Architecture**: 64-bit architecture  `ARCH=arm64`
  **Toolchain**: `CROSS_COMPILE=aarch64-linux-` (Bootlin toolchain `2026.08-1`)

- One build produces **three** kinds of deliverable. What are they, and where does each land in the tree?

1. Kernel Images
- Bootable kernel image: arch/arm64/boot/Image
- ELF kernel image (for GDB debugging): vmlinux
2. Device Tree Files
- Device Tree Blob (DTB): arch/arm64/boot/dts/broadcom/bcm2710-rpi-zero-2-w.dtb
- Device Tree Overlay (DTBO): arch/arm64/boot/dts/overlays/disable-bt.dtbo
3. Kernel Modules
- Module files: .ko files generated in various locations throughout the build tree, depending on the module.

- ❓ How do you confirm the file you produced is an arm64 kernel and not an x86 one — _without_ booting it? (Hint: one command, and it is in the lesson.)

```shell
file arch/arm64/boot/Image 
arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages
```

## 5. Deploy to the card

Unmount existing partitions:

```shell
sudo umount /dev/sdX1
```

Create a new MBR partition table and two partitions:

```shell
sudo parted /dev/sdX --script mklabel msdos

sudo parted /dev/sdX --script \
  mkpart primary fat32 1MiB 1025MiB

sudo parted /dev/sdX --script \
  mkpart primary ext4 1025MiB 100%
```

Format both partitions:

```shell
sudo mkfs.vfat -F 32 -n boot /dev/sdX1
sudo mkfs.ext4 -L rootfs /dev/sdX2
```

Verify:

```shell
lsblk -f /dev/sdX
```

Copy the boot files to the `boot` partition.

```shell
sudo cp arch/arm64/boot/Image /mnt/boot/kernel8.img
sudo cp arch/arm64/boot/dts/broadcom/bcm2710-rpi-zero-2-w.dtb /mnt/boot/
sudo cp arch/arm64/boot/dts/overlays/disable-bt.dtbo /mnt/boot/overlays/
```

The boot partition has to be **FAT32** because the **Raspberry Pi's boot firmware** needs to read boot files from a filesystem it supports.

Install modules to the root filesystem:

```shell
sudo make INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

Verify installation:

```shell
ls /mnt/rootfs/lib/modules/
6.18.70-v8-kyawminkhant+
```

## 6. Boot it and capture the evidence

### Setting up minimal rootfs using BusyBox

**Download and configure BusyBox**:

```shell
make defconfig
make menuconfig
```

 In `menuconfig`:
 - Disable `tc` and `SHA1_HWACCEL`.
- Enable **Build static binary (no shared libs)** under **Settings**.

**Cross-compile BusyBox**:

```shell
make ARCH=arm64 CROSS_COMPILE=aarch64-linux- -j$(nproc)
```

**Install BusyBox into the root filesystem**:

```shell
sudo env "PATH=$PATH" make ARCH=arm64 CROSS_COMPILE=aarch64-linux- \
	CONFIG_PREFIX=/mnt/rootfs install
```

**Create the required rootfs directories**

```shell
sudo mkdir -p /mnt/rootfs/{dev,proc,sys,etc/init.d}
```

**Configure BusyBox init**

Create `/mnt/rootfs/etc/inittab` with the following contents:

```shell
::sysinit:/etc/init.d/rcS
ttyAMA0::askfirst:/bin/sh
```

**Create the initialization script**
   
Create `/mnt/rootfs/etc/init.d/rcS` with the following contents:

```shell
 #!/bin/sh
  
mount -t proc proc /proc
mount -t sysfs sysfs /sys
   
echo "BusyBox started"
```

Make the script executable:

```shell
sudo chmod +x /mnt/rootfs/etc/init.d/rcS
```

### Boot log

- **Serial log:** See [`boot.log`](./boot.log).

## Problems Faced & Fixes

### No serial output after kernel loaded

To show kernel boot log in `console`, device tree overlay `disable-bt.dto` needed to be applied:

```shell
U-Boot> fatload mmc 0:1 ${fdt_addr_r} bcm2710-rpi-zero-2-w.dtb
U-Boot> fdt addr ${fdt_addr_r}
U-Boot> fdt resize 8192
U-Boot> setenv ovaddr 0x04000000
U-Boot> fatload mmc 0:1 ${ovaddr} overlays/disable-bt.dtbo
U-Boot> saveenv
U-Boot> fdt apply ${ovaddr}
```

### No root file system

The initial kernel build did not include a root filesystem, so I could not run  commands such as `uname -r` and `/proc/version`. So, I built a **[minimal root filesystem using BusyBox](#setting-up-minimal-rootfs-using-busybox)** to provide an userspace.
