---
title: "Flashing Firmware onto Sensor Watch"
linkTitle: "Flashing Firmware onto Sensor Watch"
weight: 15
---
The small spade at the top of Sensor Watch is designed to plug directly into a USB Micro B cable. This allows you to flash new firmware directly onto the device via the built-in UF2 bootloader.

To accomplish this, disassemble your watch completely, and plug the Sensor Watch board into a USB Micro B cable plugged into your computer. Double tap the tiny Reset button on the back of the board; the LED should begin to pulse red (or blue, for Special Edition boards). You should see a disk drive called "WATCHBOOT" appear on your computer.

Drag a UF2 file with the firmware you want to use onto the WATCHBOOT drive. You can find some [prebuilt firmware images](/docs/firmware/prebuilt/) right here on the Sensor Watch website, or you can [build your own firmware](/docs/movement/building/) with just the watch faces you want to wear.

After you drag the file over to WATCHBOOT, the LED should pulse intensely for a few seconds, and then turn off. This signals that the firmware has uploaded successfully; you can now reassemble the watch and wear the new firmware on your wrist.

**NOTE:** As a failsafe (in case the watch inadvertently enters bootloader mode while being worn), the bootloader is programmed to exit after 60 seconds of inactivity. This means that once you enter bootloader mode (red LED pulsing), you have one minute to copy over your firmware, or the watch will exit bootloader mode, and you will have to double-tap reset again.


### Troubleshooting `WATCHBOOT` on Linux

On some Linux systems (e.g., Ubuntu), `WATCHBOOT` may appear in the file manager but fail to open, disappear unexpectedly, or report errors such as "an operation is already pending." 
This can happen when background services such as `fwupd` probe the UF2 bootloader's virtual USB mass-storage device.

`WATCHBOOT` is not a normal flash drive. It is a small virtual FAT filesystem exposed by the UF2 bootloader, and it should not be repartitioned or repaired with tools such as `fdisk`, `fsck`, or GParted.

#### 1. Confirm that the board is in bootloader mode

Connect the Sensor Watch board over USB and double-tap the Reset button. The LED should pulse.

Check the USB device:

```sh
lsusb | grep 1209
```

In bootloader mode, Sensor Watch Lite should appear as:

```text
1209:2150 Generic Sensor Watch Lite
```

If instead you see product ID `2151`, the normal Sensor Watch firmware is running rather than the bootloader. Double-tap Reset again.

You can also monitor USB events live:

```sh
sudo journalctl -kf
```

or:

```sh
sudo dmesg -w
```

#### 2. Temporarily stop `fwupd`

If `WATCHBOOT` appears but cannot be opened, first unplug the Sensor Watch and temporarily stop `fwupd`:

```sh
sudo systemctl stop fwupd.service
```

To prevent D-Bus from immediately starting it again while troubleshooting, you can temporarily mask the service:

```sh
sudo systemctl mask --runtime fwupd.service
```

Check its state with:

```sh
systemctl status fwupd.service
```

Then reconnect the Sensor Watch and double-tap Reset again.

The `--runtime` mask is temporary and does not survive a reboot.

#### 3. Check whether `WATCHBOOT` is already mounted

Do not rely solely on the file manager. Check the block device directly:

```sh
lsblk -o NAME,PATH,SIZE,FSTYPE,LABEL,MOUNTPOINTS,MODEL
```

A working Sensor Watch bootloader may look similar to:

```text
sda  /dev/sda  7.8M  vfat  WATCHBOOT  /run/media/user/WATCHBOOT
```

You can also look up the device by filesystem label:

```sh
ls -l /dev/disk/by-label/WATCHBOOT
```

If `lsblk` already shows a mount point, there is no need to mount it again.

For example:

```sh
ls -la /run/media/$USER/WATCHBOOT
```

A normal UF2 volume should contain files similar to:

```text
CURRENT.UF2
INDEX.HTM
INFO_UF2.TXT
```

You can inspect the bootloader information with:

```sh
cat /run/media/$USER/WATCHBOOT/INFO_UF2.TXT
```

#### 4. Mount it manually if necessary

If `WATCHBOOT` exists as a block device but is not mounted, use UDisks rather than `mount` directly:

```sh
udisksctl mount -b /dev/disk/by-label/WATCHBOOT
```

UDisks should report the resulting mount point, for example:

```text
Mounted /dev/sda at /run/media/user/WATCHBOOT
```

Then verify:

```sh
ls -la /run/media/$USER/WATCHBOOT
```

#### 5. If the graphical file manager is stuck

If GNOME Files / Nautilus reports that an operation is already pending, quit it:

```sh
nautilus -q
```

If necessary, restart UDisks:

```sh
sudo systemctl restart udisks2.service
```

Do this only when you are not copying data to other removable disks.

Then reconnect the Sensor Watch, double-tap Reset, and check again with:

```sh
lsblk -o NAME,PATH,SIZE,FSTYPE,LABEL,MOUNTPOINTS
```

#### 6. Copy the UF2 firmware from the command line

Once `WATCHBOOT` is mounted, copy the firmware directly to its mount point:

```sh
cp -v ~/Downloads/firmware.uf2 /run/media/$USER/WATCHBOOT/
```

If you are running the command from a root shell, remember that `~` expands to `/root`, not to your normal user's home directory. In that case use the full path, for example:

```sh
cp -v /home/user/Downloads/firmware.uf2 /run/media/user/WATCHBOOT/
```

A successful copy may look like:

```text
'/home/user/Downloads/firmware.uf2' -> '/run/media/user/WATCHBOOT/firmware.uf2'
```

The board should reboot immediately after receiving a valid UF2 file. As a result, the `WATCHBOOT` drive will disappear. This is expected and normally indicates that flashing succeeded.

#### 7. Confirm that the new firmware is running

After the reboot:

```sh
lsusb | grep 1209
```

The device should now appear with product ID `2151`, for example:

```text
1209:2151 Sensor Watch
```

The kernel may also create a USB serial device:

```sh
dmesg | tail -30
```

with a line similar to:

```text
cdc_acm 3-3:1.0: ttyACM0: USB ACM device
```

At this point the normal Sensor Watch firmware is running.

#### 8. Re-enable `fwupd`

If you masked `fwupd` temporarily, restore it after flashing:

```sh
sudo systemctl unmask --runtime fwupd.service
sudo systemctl start fwupd.service
```

Verify:

```sh
systemctl status fwupd.service
```

#### Additional notes

The bootloader exits automatically after a short period of inactivity, so if `WATCHBOOT` disappears before you copy the firmware, double-tap Reset again.

If a process appears to be stuck accessing the device, inspect it with:

```sh
ps -eo pid,stat,wchan:32,cmd | grep -E '[f]disk|[u]disks|[f]wupd'
```

A process in `D` state is waiting in uninterruptible kernel I/O. In that situation, unplugging the Sensor Watch usually allows the blocked operation to clear.

Do NOT run commands such as:

```sh
fdisk /dev/sdX
fsck /dev/sdX
mkfs.vfat /dev/sdX
```

against the `WATCHBOOT` device. The UF2 bootloader's virtual filesystem is only intended as a destination for `.uf2` firmware files.
