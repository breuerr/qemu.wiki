# Overview
[QEMU](http://wiki.qemu.org/Main_Page) with cg14 video for the [SPARCstation 20](http://en.wikipedia.org/wiki/SPARCstation_20) emulation.

Example usage:
`qemu-system-sparc -M SS-20 -bios ./ss20_v2.25_rom -cpu "TI SuperSparc 60" -g 1152x900`

Supported default resolutions: 1024x768 \*, 1152x900, 1280x1024, and 1600x1280  
\* Note: 1024x768 will default to TCX instead of cg14, use 1025x768 as a workaround.

Once in OBP, the following resolution options are available:  
- r1920x1080x72  
- r1024x768x70  
- r1280x1024x66  
- r1600x1280x66  
- r1024x768x66  
- r1152x900x76  
- r1152x900x66  
- r1280x1024x76m  
- r1600x1280x76m  
- r1024x768x60  
For example: `setenv output-device screen:r1024x768x60` then reset.  
Custom resolutions are possible, see [cg14 custom resolutions](http://mail-index.netbsd.org/port-sparc/2008/08/08/msg000133.html)  

### Solaris notes
- X server display doesn't work because the SX accelerator is not implemented.
- when booting, run `boot net` first to initialize ledma, otherwise the network driver either hangs or crashes.
- More info on booting Solaris at <http://tyom.blogspot.com/>

### More info
Documentation for [[cg14]] (the frame buffer) and [[SX]] (the acceleration).
