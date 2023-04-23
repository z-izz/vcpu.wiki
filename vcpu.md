vcpu extracts the data from the VM config file and runs QEMU with the said config.

Usage: `vcpu [VM name]`

It also asks if you finished installing the OS if it finds that the boot order is booting for the cdrom drive.

A working example would be `vcpu UbuntuSever`