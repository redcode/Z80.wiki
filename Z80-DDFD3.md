**Platform:** ZX Spectrum  
**Author:** Helcmanovsky, Peter  
**Release date:** 2022-06-10  
**License:** MIT  
**Links:** [Discord post](https://discord.com/channels/654774470652723220/689220116801650811/984937523941879858)  
**Download:**
[zip](https://zxe.io/depot/software/ZX%20Spectrum/Z80%20DDFD3%20%282022-06-10%29%28Helcmanovsky%2C%20Peter%29%5B%21%5D.zip)
<sub><sup>(hosted)</sup></sub> -
[zip](https://cdn.discordapp.com/attachments/689220116801650811/984937523769929729/z80_ddfd3..zip)
<sub><sup>(Discord post)</sup></sub>

## Description

Checks if machine code `DD DD E5` does execute as `push ix`. Some emulators may incorrectly eat two `DD` prefixes as special kind of `nop`, forgetting the prefix completely and execute `E5` on its own after that.

Green border means the expected `push ix` was executed, red border means the CPU lost `DD` prefix state and executed `push hl` (`E5` machine code).

## Expected results

![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20DDFD3%20%282022-06-10%29%28Helcmanovsky%2C%20Peter%29.gif)