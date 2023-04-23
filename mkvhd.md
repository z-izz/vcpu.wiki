mkvhd is a tool that vcpu uses to make a virtual hard disk with only one command.

Usage: `mkvhd [output file] [size in gb] [--silent option]`

> The `--silent` option is optional. You can use `--silent` to skip the confirmation.

It just creates a virtual hard disk with the name of `output file` and the size of `size in gb`. It also creates it using a raw format.

A working example of mkvhd would be: `mkvhd Test.vhd 1`