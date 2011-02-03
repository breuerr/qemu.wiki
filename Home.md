[QEMU](http://wiki.qemu.org/Main_Page) with cg14 video for the [SPARCstation 20](http://en.wikipedia.org/wiki/SPARCstation_20) emulation.

Example usage:
`qemu-system-sparc -M SS-20 -bios ./ss20_v2.25_rom -cpu "TI SuperSparc 60" -g 1152x900`

Other supported resolutions: 1280x1024, 1600x1280

Solaris still fails to display anything useful because the SX accelerator is not implemented.

More info on booting Solaris at <http://tyom.blogspot.com/>