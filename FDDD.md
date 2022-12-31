**Platform:** ZX Spectrum  
**Author:** Woodmass, Mark  
**Release date:** 2008-03-08 <sup>_(unreleased, provided by the author)_</sup>  
**Links:** [Discord post](https://discord.com/channels/654774470652723220/689220116801650811/980762018007117844)  
**Download:**
[tap](https://zxe.io/depot/software/ZX%20Spectrum/FDDD%20%282008-03-08%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap),
[asm](https://zxe.io/depot/software/ZX%20Spectrum/FDDD%20%282008-03-08%29%28Woodmass%2C%20Mark%29%5B%21%5D.asm)
<sub><sup>(hosted)</sup></sub> -
[zip](https://cdn.discordapp.com/attachments/689220116801650811/980762017755451452/fddd.zip)
<sub><sup>(Discord post)</sup></sub>

## Description

This test needs the "allRAM" mode introduced in the ZX Spectrum +3 model (+2A as well).

Test fills four 16 KiB banks with `FD DD` byte pairs, and does switch to "allram" mode creating solid 64kiB of `FD DD FD DD ...` block, executing the FD/DD prefixes infinitely, with interrupts disabled (IFF1=0 upon entering the allram mode).

## Expected results

Static (flashing) screen filled with `FD DD` bytes (vertical stripes with flashing bright cyan/white and magenda/cyan attributes), CPU not reacting to interrupt requests (also NMI), only reacts to reset or power cycle. The stack pointer is set into attributes area, so any change in the attributes signals incorrect Z80 emulation, allowing for some other code being executed.

This test was patched for variant [[FDDD2]] which enters the allRAM 64 KiB `FD DD` block with interrupts enabled (IFF1=1).