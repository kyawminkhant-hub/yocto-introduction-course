## 🛠️ Part 1 — Build the Binaries

**Task 1.1 — Clone the source.** 

*Choice:* **full clone**

*Question:_ what is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?

A full clone downloads the complete history, including all branches and historical commits. It can be useful when developing U-Boot, comparing versions, or tracking changes across releases. However, it requires more download time and disk space.

```shell
git clone https://source.denx.de/u-boot/u-boot.git
```

A shallow, single-branch clone downloads only a limited commit history for the specified branch or tag. It is faster and requires less disk space, making it suitable when we only need to build and test a specific release.

```shell
git clone --depth 1 --single-branch --branch v2026.04 \
    https://source.denx.de/u-boot/u-boot.git
```

**Task 1.2 — Identify your board.**

*Board:* **Raspberry Pi Zero 2 W**
*Architecture:* **64-bit** 
`defconfig` *name*: `rpi_arm64_defconfig`

**Task 1.3 — Install the toolchain.**

*GCC compiler for host*: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
*GCC cross compiler for target*: `aarch64-none-linux-gnu-gcc` 

**Task 1.4 — Configure the build.**

Configure for Raspberry Pi Zero 2 W (64-bit):

```shell
make O=build rpi_arm64_defconfig
```

**Task 1.5 — Point the build at your cross-compiler**

Export the cross-compiler environment:

```shell
export ARCH=arm
export CROSS_COMPILE=aarch64-none-linux-gnu-
```

**Task 1.6 — Build, then collect the outputs.**

Build:

```shell
make O=build -j$(nproc) 2>&1 | tee build.log
```

Collect the outputs:
* U-Boot binary: `build/u-boot.bin`
* Raspberry Pi Zero 2 W device tree blob: `bcm2710-rpi-zero-2-w.dtb`

_Question:_ the DTB filename encodes your model. For Rpi 4 it's `bcm2711-rpi-4-b.dtb`. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?

```
# Pattern
<SoC>-<board-model>.dtb

# Raspberry Pi 2 Model B
bcm2836-rpi-2-b.dtb
``` 

## 💾 Part 2 — Prepare Binaries and Flash the SD Card

**Task 2.1 — Fetch the firmware blobs.**

```shell
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

**Task 2.2 — Copy the right blobs.**

For **Raspberry Pi Zero 2 W**:
- `boot/bcm2710-rpi-zero-2-w.dtb`
- `boot/bootcode.bin`
- `boot/start.elf
- `boot/fixup.dat`
- `boot/overlays/disable-bt.dtbo`

Reference:
https://www.raspberrypi.com/documentation/computers/configuration.html

_Question:_ which of these does the Rpi 4 need, and which does it skip? Why is the `start*.elf` filename different across models?

Raspberry Pi 4 skips `bootcode.bin` because has an onboard EEPROM bootloader, so it does not need the separate `bootcode.bin` loaded from SD card. `start4.elf`, `fixup4.dat` and `disable-bt.dtbo` are required.

Different RPi models use different GPU firmware versions and hardware configurations.

- `start.elf` is used by earlier models, such as the Zero, Zero 2 W, Pi 2 and Pi 3.
- `start4.elf` is used by the Pi 4 family.
- Raspberry Pi 5 uses a different boot architecture and does not use this firmware pair.

**Task 2.3 — Write a minimal `config.txt`.**

```text
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

 **Task 2.4 — Find and format the SD card.**

Find SD card device:
```shell
sudo dmesg | tail
```

Format:
```shell
sudo umount /dev/sdX1
sudo parted /dev/sdX --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdX1
```

**Task 2.5 — Copy the boot files and flash.**

Mount and copy the boot files:

```shell
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp start.elf fixup.dat bcm2710-rpi-zero-2-w.dtb u-boot.bin config.txt /mnt/boot/
sudo mkdir /mnt/boot/overlays
sudo cp disable-bt.dtbo /mnt/boot/overlays
sync
sudo umount /mnt/boot
```

**Task 2.6 — Boot the board.**

```shell
U-Boot 2026.04 (Dec 19 2026 - 16:57:40 +0700)

DRAM:  448 MiB
RPI Zero 2 W (0x902120)
Core:  87 devices, 13 uclasses, devicetree: board
MMC:   mmc@7e202000: 0, mmcnr@7e300000: 1
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
USB DWC2
Bus usb@7e980000: 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
Card did not respond to voltage select! : -110
Cannot persist EFI variables without system partition
Missing RNG device for EFI_RNG_PROTOCOL
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 0' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
U-Boot> 
```
