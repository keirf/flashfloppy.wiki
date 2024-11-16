- [Physical Floppy-Drive Interface](#physical-floppy-drive-interface)
- [USB Storage](#usb-storage)
- [Theory of Operation](#theory-of-operation)
- [Configuration Files](#configuration-files)

## Physical Floppy-Drive Interface

By default FlashFloppy will emulate the Shugart floppy interface. This
is compatible with a broad range of systems including Amiga, Atari ST,
Amstrad CPC, and many other devices. Shugart-compatible systems will
typically expect the Gotek to respond as 'unit 0'. Therefore place the
selection jumper at location S0 at the rear of the Gotek.

IBM PC compatibles use a slightly modified interface which places the
disk-changed signal on a different pin. To select this interface mode
place a jumper at location JC at the rear of the Gotek. The host
system may expect the Gotek to respond as 'unit 1': in this case place
the selection jumper at location S1 at the rear of the Gotek.

An alternative method to specify the interface mode (Shugart or PC) is
via the [FF.CFG file][ffcfg].

**SFRKC30.AT2:** This Gotek model may not have JC marked in the usual
jumper position. In this case the only way to specify IBM PC interface
mode is via FF.CFG.

See [Host Platforms](Host-Platforms) for detailed instructions and
troubleshooting for specific host systems.

## USB Storage

FlashFloppy requires a USB drive formatted with FAT32 (note that ExFAT
and NTFS are *not* supported). Most USB sticks are factory-formatted
appropriately.

## Theory of Operation

FlashFloppy acts as a kind of disk jukebox, allowing you to
[navigate](Image-Navigation-Modes) and mount any one of the disk-image
files contained on the USB drive's FAT filesystem.

With a USB drive inserted, FlashFloppy is at all times in one of
three operating modes:
- **Navigation/Selector:** Choose between available disk-image files. No
image is mounted or inserted while in this mode.
- **Emulation:** A single disk image is mounted and inserted.
Disk/track status is displayed.
- **Eject:** Image is mounted but ejected. On an LCD/OLED display the
eject menu is displayed.

## Configuration Files

FlashFloppy has a number of optional configuration files:
- [**FF.CFG**](FF.CFG-Configuration-File): Global configuration of
drive emulation, display handling, etc
- [**IMG.CFG**](IMG.CFG-Configuration-File): Manual configuration of
IMG/IMA ("Raw") track layouts
- **IMAGE_A.CFG** / **INIT_A.CFG**: Last/initial image to load

These can be placed either in the FF/ subfolder, or in the root of your
USB drive. Note that if FF/ exists, the root folder is not searched!

In [HxC Compatibility mode](Image-Navigation-Modes#hxc-compatibility-mode),
the HXCSDFE.CFG and AUTOBOOT.HFE files must always be in the root folder,
regardless of whether FF/ exists.

[ffcfg]: FF.CFG-Configuration-File
