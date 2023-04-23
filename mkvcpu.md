mkvcpu is a tool to create a new vcpu VM.

Usage: `mkvcpu [VM name] [RAM size in MB] [CDROM image file] [HDD size in GB]`

First, mkvcpu checks if you have a `vcpu` folder in your home directory, if it's not there, it will create it automatically.

Then, it uses the <a href="https://github.com/z-izz/vcpu/wiki/mkvhd">mkvhd</a> tool to create a virtual hard disk for your VM.

After that, it creates a VM configuration file. It's in the format of `[RAM size in MB]|[CDROM image file]|[boot device]`

> mkvcpu puts the VM config & VHD in ~/vcpu/[VM name].vcpu & ~/vcpu/[VM name].vhd.

A working example of mkvcpu would be: `mkvcpu UbuntuServer 4096 ubuntu-23.04-live-server-amd64.iso 15`.