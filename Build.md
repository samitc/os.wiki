## Build
to build the operation system you need to have a linux machine (may work on windows too but not tested) with:
* make
* gcc (clang may work also but not tested)

to build simply run make in the root directory
the building process create a file called floppy.img.
the file contains raw data to be copy to floppy (with dd for example)

## Run
running the operation system can be done with qemu:
To run the operation system with qemu write qemu -fda floppy.img as the fda flag is for mount the floppy.
if there is no window for the qemu add the flag -curses to force qemu work in console mode.

## Debug
gdb can be used to debug the kernel of the operation system:
1. run qemu as above but add two flags:
    * -s (wait for gdb to connect on tcp::1234)
    * -S (start the operation system in stopped mode)
1. enter the gdb to start the debugging session
1. run in gdb: target remote tcp::1234
1. load the kernel symbol with: symbol-file kernel.o