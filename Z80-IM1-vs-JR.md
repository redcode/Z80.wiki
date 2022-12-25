**Platform:** ZX Spectrum  
**Author:** Helcmanovsky, Peter  
**Release date:** 2022-02-11  
**License:** MIT  
**Links:** [Discord post 1](https://discord.com/channels/654774470652723220/689220116801650811/941800285611917364), [Discord post 2](https://discord.com/channels/654774470652723220/689220116801650811/941804207533596802)  
**Download:**
[tap](https://zxe.io/depot/software/ZX%20Spectrum/Z80%20IM1%20vs%20JR%20%282022-02-11%29%28Helcmanovsky%2C%20Peter%29%5B%21%5D.tap),
[asm](https://zxe.io/depot/software/ZX%20Spectrum/Z80%20IM1%20vs%20JR%20%282022-02-11%29%28Helcmanovsky%2C%20Peter%29%5B%21%5D.asm)
<sub><sup>(hosted)</sup></sub> —
[tap](https://cdn.discordapp.com/attachments/689220116801650811/941800285486067802/z80im1jr.tap), [asm](https://cdn.discordapp.com/attachments/689220116801650811/941804207340675162/z80_im1_vs_jr.asm)
<sub><sup>(Discord post)</sup></sub>

## Description

Test to verify that IM1 mode will call handler at `38h` even when interrupt happens during `jr` instruction and never the `30h` handler (the [Visual Z80 Remix](https://floooh.github.io/visualz80remix) simulator [had a bug](https://github.com/floooh/v6502r/issues/2#issue-1036706422) and was wrongly landing at `30h` when IM1 interrupt happened during `jr` instruction).

How it works:

Waits for interrupt with `halt`, prepares values in registers (BC=2, HL=0) and goes into long-enough block of `jr $+2` instructions to hit another interrupt request during `jr`. At the end of the block it returns back to BASIC with zero when IM1 handler at `38h` was called and some non-zero address when [`BC_SPACES`](https://skoolkid.github.io/rom/asm/0030.html) at `30h` was called.

Accidentally called `30h` routine would work as `BC_SPACES`, allocating BC bytes of the BASIC work buffer and return address to the new space in HL, while `38h` IM1 handler does preserve all register, so HL will stay zero, then HL is returned to BASIC as return value and checked by the BASIC part of test to print result.

## Expected results

![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20IM1%20vs%20JR%20%282022-02-11%29%28Helcmanovsky%2C%20Peter%29.gif)