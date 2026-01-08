## Zilog NMOS `ld a,{i|r}`

Due to a bug, Z80 NMOS models from Zilog reset PF when an INT is accepted during the execution of the `ld a,{i|r}` instructions.

### References

* Zilog (1989-01). _"[Z80 Family Data Book](https://zxe.io/depot/documents/technical/Z80%20Family%20Data%20Book%20%281989-01%29%28Zilog%29%28%2300-2490-01%29%28en%29.pdf)"_, pp. 412-413.
* Roshchin, Ivan (1998). _"[Undocumented Feature of the Z80 Processor](https://zxpress.ru/article.php?id=7820)"_.

## Zilog CMOS `out (c),0`

The `out (c),0` instruction behaves as `out (c),255` on Z80 CMOS models from Zilog.

This was first discovered by [Simon Cooke](https://www.worldofsam.org/people/simon-cooke), who [reported](https://groups.google.com/g/comp.os.cpm/c/HfSTFpaIkuU/m/KotvMWu3bZoJ) it on Usenet in 1996. Later, in 2004, [Colin Piggot](https://www.worldofsam.org/people/colin-piggot) rediscovered it with his SAM Coupé when running a demo for SCPDU 6, coincidentally written by Simon Cooke. In 2008, this was once again [rediscovered](https://msx.org/forum/development/msx-development/bug-z80-emulation-or-tr-hw) by the MSX community.

### References

* https://sinclair.wiki.zxnet.co.uk/wiki/Z80

## Special RESET during the HALT state

See Tony Brewer's [[article|Z80 CPU Bug]].