# Introduction
The kernel shell is a shell-type interface (as it's name suggests) that can be accessed in the kernel by pressing the [kernel shell boot key](https://github.com/obiwac/AQUA-2.X-x86/wiki/Boot-keys). This basic shell is used for debugging, and will only work in text mode (although you could use it will the serial output if you modify the kernel a little bit and set the `print_force_serial` variable to `1` in `src/c/common/print`).
There are currently 15 commands that you can run in this mode, all of which are listed below.

## bda
This reads the BIOS description area. Does nothing more, nothing left. This is useful for seeing stuff like if the screen is monochrome or colour, or how many drives are attached. Admittedly this command is not really useful compared to these other commands.

## int
This lets you know if interrupts are enabled.

## log
This is a test command and should not be used. It outputs the first 1024 bytes of the VGA log.

## mboot
This parses the multiboot structure provided by GRUB. This is useful for seeing info on the amount of mods loaded, the memory map and seeing what the video mode is (although if you are running this command you are almost certainly in 80x25 text mode).

## cpu
This runs CPUID and will give you processor information, like what technologies it supports, from what vendor it comes from and what it's name is. This is useful for, well, detecting what CPU you have on a particular machine.

## smbios
This will try and find the SMBIOS, and print out it's version number. As of now, it is not fully implemented, and doesn't even work on most machines.

## ram
This will print out the amount of RAM you have in your system in KB (most precise) and as a visually appealing automatic unit selection (but with less precision). For example: `1 MB (1024 KB)`

## ata
This will scan though all the ATA drives on your system, and attempt to identify them if it finds them. This is not a reliable way, however, for detecting the amount of drives you have attached to your system. For that, use the `bda` command.

## pci
This will scan though all the PCI devices on your system, and attempt to find it's vendor name and it's name (assuming of course it has a PCI database at it's disposal, which you are not guaranteed to have if you build AQUA yourself. To create a PCI database yourself, run

```bash
$ make pci-database
```

and then, on your next compilation, AQUA will be built with the PCI database you made). If it manages to detect them, it will also select a graphics device, a sound device and a networking device, and display them to you, assuming they are the primary ones.

## usb
This will scan though all the USB host controllers (OHCI, UHCI, EHCI and XHCI). You can have multiple of each controller, in which case it will list all of them. **NOTE**: Running `pci` will add to the amount of USB host controllers displayed.

## poweroff
This runs an ACPI poweroff. Pretty self-explanatory.

## reboot
Attempts a list of procedures to attempt and reboot your system (ACPI poweroff, PS/2 reboot 1, PS/2 reboot 2 and finally if all else fails, triple fault).

## aqua
Passes on into the [AQUA DE](https://github.com/obiwac/AQUA-2.X-x86/wiki/AQUA-DE). **NOTE**: IRQs will not be enabled moving into the [AQUA DE](https://github.com/obiwac/AQUA-2.X-x86/wiki/AQUA-DE).

## clear
Clears the screen (only in text mode).

## help
Prints a list of all available commands.

# Notes
* You can not produce capital letters with the extremely basic keyboard input system.