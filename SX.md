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
