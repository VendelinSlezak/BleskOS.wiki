# First sector

Everything starts at [source/bootloader/bootloader.asm](https://github.com/VendelinSlezak/BleskOS/blob/master/source/bootloader/bootloader.asm). Sector 0 as first thing enable A20 and as second thing it loads rest of bootloader. Rest of bootloader is 4 sectors long and is written to bleskos image from sector 1. Sector 0 use BIOS interrupt int 13h ah = 0x2. If loading fails three times, it print „Error“ at left up corner of screen on VGA mode. This is done by direct writing to VGA memory, not BIOS interrupts.

# Bootloader

Bootloader itself at first show screen where you can select if you can boot BleskOS normally, or with special options. Now only difference is that in special options boot BleskOS set VESA graphic mode manually selected by user, and in normal boot it looks for best VESA graphic mode.

**Manual selecting of graphic mode**

At boot screen press [a] and then [g] Now you see number of actual mode. Under is hex value of mode attributes (refer to VESA specification for its exact meaning), then width, then heigth and then bpp of mode. You can change mode number by arrows. Actually displayed mode is selected mode. By default there is selected mode 0x118 what in emulators mean 1024x768x24 mode.

When you select to boot BleskOS, booting sequence goes as follows:
- If you selected normal BleskOS boot, as first is called method highest_graphic_mode that finds best VESA graphic mode. This methods also aborts all modes that are wider than best monitor graphic mode given by EDID.
- Bootloader show „Loading BleskOS...“
- Bootloader clear memory where is loads data which can be obtained only by BIOS interrupts and BleskOS will later read them in C code
- Bootloader loads 50 entries of memory map by BIOS interrupt int 15h eax = 0xE820. I have never seen computer with more than 20 entries, so 50 should be more than enough.
- Bootloader loads monitor EDID information by BIOS interrupt int 15h ax = 0x4F15.
- Bootloader loads BleskOS code either by BIOS interrupt int 13h ah = 0x42 if we are reading from hard disk/USB emulated as hard disk, or by BIOS interrupt int 13h ah = 0x2 if we are reading from floppy/USB emulated as floppy/optical disk. BleskOS code is loaded at offset 0x10000. Currently ah = 0x2 loads 360 KB and ah = 0x42 loads 384 KB. BleskOS code is written to bleskos image from sector 5.
- Bootloader set VESA mode and load mode informations.
- Bootloader load GDT table that allow using max 4 GB of memory
- Bootloader enter protected mode (32-bit mode)
- Bootloader sets stack pointer
- Bootloader jumps execution to loaded BleskOS code at memory 0x10000.

# bleskos.asm

First thing of BleskOS code is content of [source/assembly/bleskos.asm](https://github.com/VendelinSlezak/BleskOS/blob/master/source/assembly/bleskos.asm). Method start just calls method bleskos() from [source/bleskos.c](https://github.com/VendelinSlezak/BleskOS/blob/master/source/bleskos.c). In case there is return from this method, computer is halted forever by hlt instruction.

# bleskos.c

Here is how [source/bleskos.c](https://github.com/VendelinSlezak/BleskOS/blob/master/source/bleskos.c) boot sequence goes:
- initalize_memory(); - this reads memory map loaded by bootloader to know what memory can be allocated
- initalize_logging(); - this allocate memory for logging so other code can log anything what is needed.
- log("BleskOS ???? update ???\n\n"); - this logs version of BleskOS, so when you open log, you see what version was used.
- log_starting_memory(); - this logs memory map
- scan_pci(); - this scans all PCI devices
- initalize_graphic(); - this sets all variabiles needed to draw on screen. In future also if there will be driver for graphic card, this will set best monitor resoultion.
- Next block of code draws and shows background of BleskOS booting screen.
- set_interrupts(); - this starts interrupts.
- set_pit(); - this sets PIT.
- read_time_format(); - this reads what time format is CMOS using.
- read_acpi_tables(); - this read useful values from ACPI tables.
- initalize_hpet(); - this initalitze HPET timer, if present.
- initalize_ps2_controller/mouse/keyboard – this initalize ps/2 related devices.
- initalize_keyboard/mouse – this initalize general keyboard/mouse drivers.
- initalize_ahci_controllers(); - this initalize AHCI controllers if present.
- initalize_ide_controllers(); - this initalize IDE controllers if present.
- initalize_sound_card(); - this initalize sound card.
- initalize_network_cards(); - this initalize usable network card. Currently it initalize only one ethernet card.
- initalize_network_stack(); - this allocates memory for network stack.
- read_ethernet_cable_status(); - if is ethernet card initalized, this reads status of connection.
- connect_to_network(); - if there is cable connected to ethernet card, BleskOS will try to get IP address by DHCP protocol to connect to network.
- initalize_usb_controllers(); - this initalize all USB controllers and initalize actually connected USB devices
- other bunch of initalize(); methods are mostly allocating memory for some purpose and they set variabiles to default values.
- log("\nEND OF BOOTING\n"); - this logs that now BleskOS ended initalizing hardware.
- mouse_cursor_x = graphic_screen_x_center; mouse_cursor_y = graphic_screen_y_center; Mouse cursor is placed to center of screen.
- bleskos_main_window(); - This runs BleskOS program Main window that shows BleskOS Main window from where you can go to other programs.