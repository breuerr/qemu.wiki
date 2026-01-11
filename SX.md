## Overview
The SX is an integer vector processor built into the memory controller of the [SPARCstation 20](http://en.wikipedia.org/wiki/SPARCstation_20) and primarily used for accelerating the [[cg14]] framebuffer under Solaris.  Also known as Sun Pixel Arithmetic Memory, or SPAM for short.

## Documentation and Related papers
Official documentation on how to program the SX is hard to come by. See https://web.archive.org/web/20140225151346/http://my.opera.com/Macallan/blog/2013/02/07/better-late-than-never

Also, here are some bits and pieces that highlight the functionality:

[Platform Notes: SPARCstation 10SX and SPARCstation 20 System Configuration Guide](http://docs.oracle.com/cd/E19455-01/806-2222-10/806-2222-10.pdf)  
mentions "Sun Pixel Arithmetic Memory" on page "v" (page 5 of pdf)

[SunDiag User's Guide: Addendum for SMCC Hardware](http://docs.oracle.com/cd/E19457-01/801-7263/801-7263.pdf)  
see section 2.7 (page 87 of pdf) for sxtest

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

## Processor Instructions
**ALU**  
add[v|s|i]  
sub[v|s|i]  
or[v|i]  
and[v|s|i]  
xor[v|s|i]  
abs  
mul  

**Vector to scaler**  
sum  
dot  

**Shift**  
sra[v|i]  
srl[v|i]  
sll[v|i]  
slf[s|i]  

**Compare, select, and rop**  
cmp[v|s]  
sel[v|s|b]  
rop[l|b|m]  

**Misc**  
saxp  
scat  
gath  
delt  
plot  

## Memory Instructions
ld[b|s|c|q|l|p]d  
ld[b|s|q|l]a  
st[b|s|c|q|l|p]d  
st[b|s|q|l]a  

**Memory options**  
precision  
conditional store  
clamp  
