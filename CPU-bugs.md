## Zilog NMOS `ld a,{i|r}`

## Zilog CMOS `out (c),0`

The `out (c),0` instruction behaves as `out (c),255` on Z80 CMOS models from Zilog.

This was first discovered by Simon Cooke, who [reported](https://groups.google.com/g/comp.os.cpm/c/HfSTFpaIkuU/m/KotvMWu3bZoJ) it on Usenet in 1996. Later, in 2004, Colin Piggot rediscovered it with his SAM Coupé when running a demo for SCPDU 6, coincidentally written by Simon Cooke. In 2008, this was once again [rediscovered](https://msx.org/forum/development/msx-development/bug-z80-emulation-or-tr-hw) by the MSX community.
