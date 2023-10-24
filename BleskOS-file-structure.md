# Root directory

### compile.sh
This file contain script that compile BleskOS to image bleskos.img that can be runned on emulators as floppy/hard disk/USB flash and can be used to prepare bootable USB flash.

### source
This folder contain all source code of BleskOS.

# source

### bootloader
This folder contain source code of BleskOS bootloader.

### assembly
This folder contain all source code that is written in assembly.

### drivers
This folder contain all source code that is related to drivers of hardware.

### libraries
This folder contain all source code that can be used by multiple programs.

### programs
This folder contain all source code of BleskOS programs.

### linker.ld
Linker file.

### bleskos.c / bleskos.h
Main BleskOS file for code in C. Includes all other code in C. Every folder in drivers and libraries folder inculde files include.c and include.h that includes files from that folder. bleskos.c/h includes only these include.c/h files. Exception are programs where are included files by program name like text_editor.c. These files also include other program files from program folder if are present, what is not case of most progams.

# source/bootloader

### bootloader.asm
This file contain bootloader that is present at start of BleskOS image. Currently it is 5 sectors long. Detail explanation of boot process how bootloader load BleskOS is on [Booting of BleskOS](https://github.com/VendelinSlezak/BleskOS/wiki/Booting-of-BleskOS).

# source/assembly

### bleskos.asm
Main BleskOS file for code in Assembly. Includes all other code in Assembly, what really mean all other files from this directory. After bootloader loads BleskOS, it jumps execution at start of this file.

### idt.asm
This file contain IDT table and code to make interrupts work.

### binary_font.asm
This file do not contain code, but binary values that are used to draw BleskOS binary font. Code for drawing binary font from values of this file can be founded at [source/libraries/drawing/draw_binary_font.c](https://github.com/VendelinSlezak/BleskOS/blob/master/source/libraries/drawing/draw_binary_font.c)

### scalable_font.asm
This file do not contain code, but binary values that are used to draw BleskOS scalable font. Code for drawing scalable font from values of this file can be founded at [source/libraries/drawing/draw_scalable_font.c](https://github.com/VendelinSlezak/BleskOS/blob/master/source/libraries/drawing/draw_scalable_font.c)

# source/drivers

### ahci
This folder contain drivers for AHCI controller.

### ethernet
This folder contain drivers for ethernet cards.

### filesystems
This folder contain drivers for filesystems and universal methods reading/writing to storage devices.

### graphic
This folder contain drivers for setting graphic mode.

### keyboard
This folder contain drivers for keyboard in general.

### mouse
This folder contain drivers for mouse in general.

### network
This folder contain drivers for network protocols and universal methods to communicate with network-related hardware, currently only ethernet cards.

### other
This folder contain all other drivers.

### ps2
This folder contain drivers for PS/2 controller.

### sound
This folder contain drivers for sound cards.

### system
This folder contain drivers used on system level such as access to ports, ACPI, PCI and so on.

### usb
This folder contain drivers for USB controllers and devices.

# source/libraries

### basic
This folder contain code for basic things as is math/string methods.

### decoders
This folder contain code for decoding coding algorithms used in more than one file format such as huffman coding/deflate and so on.

### drawing
This folder contain code for drawing fonts or drawing in general.

### file_dialog
This folder contain code for Open/Save file dialog. 

### graphic_formats
This folder contain code for decoding graphic formats to raw RGB data.

### graphic_user_interface_elements
This folder contain code for elements of GUI such as buttons/scrollbars and so on.

### logging
This folder contain code for logging.

### program_interface
This folder contain code that is base of drawing and functionality of all programs.

### sound_formats
This folder contain code for decoding sound formats to raw PCM data.

### text_formats
This folder contain code for decoding text formats to 16-bit unicode text.

# source/programs

Folders contains source code of programs.