## Overview
The SX is an integer vector processor built into the memory controller of the [SPARCstation 20](http://en.wikipedia.org/wiki/SPARCstation_20) and primarily used for accelerating the [[cg14]] framebuffer under Solaris.  Also known as Sun Pixel Arithmetic Memory, or SPAM for short.

## Related papers
The sources of documentation that I've found so far are in the following papers:

[A Memory Controller with an Integrated Graphics Processor](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=393357)  
ICCD 1993, pp. 324-338

[Programmable image processing in a memory controller](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=413804)  
ICIP 1994, Volume 3, pp. 672-677

[Pixel Processing in a Memory Controller](http://doi.ieeecomputersociety.org/10.1109/38.364964)  
IEEE Computer Graphics, Jan 1995 (Vol 15, Issue 1) pp. 51-61

## Features
- 128 registers (8 special purpose, register 0 is always 0)
- vectorized RISC-like instructions
- can access DRAM and VRAM only
- instruction queue is 64 entry, 32-bit wide
- memory instructions have a count of 1 to 32
- processor instructions have a count of 1 to 16
