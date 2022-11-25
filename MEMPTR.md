| Assembly | New MEMPTR value
| -------- | --- |
| `ld J,(XY+OFFSET)`<br>`ld (XY+OFFSET),K`<br>`ld (XY+OFFSET),BYTE`<br>`U [a,](XY+OFFSET)`<br>`V (XY+OFFSET)`<br>`G (XY+OFFSET)`<br>`G (XY+OFFSET),K`<br>`bit N,(XY+OFFSET)`<br>`M N,(XY+OFFSET)`<br>`M N,(XY+OFFSET),K` | `XY + OFFSET` |
| `ld a,(bc)` | `bc + 1` |
| `ld a,(de)` | `de + 1` |
| `ld a,(WORD)` | `WORD + 1` |
| `ld (bc),a` | high byte: `a`<br>low byte: `c + 1` |
| `ld (de),a` | high byte: `a`<br>low byte: `e + 1` |
| `ld (WORD),a` | high byte: `a`<br>low byte: the least significant byte of `WORD` |
| `ld hl,(WORD)`<br>`ld SS,(WORD)`<br>`ld XY,(WORD)`<br>`ld (WORD),hl`<br>`ld (WORD),SS`<br>`ld (WORD),XY` | `WORD + 1` |
| `ex (sp),hl`<br>`ex (sp),XY` | <code>(sp)<sub>i</sub></code> |
| `ldir`<br>`lddr` | if <code>(bc<sub>o</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code> |
| `cpi` | `memptr + 1` |
| `cpir` | if <code>bc<sub>o</sub></code> and <code>a != (hl<sub>i</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code><br>else:<br>&emsp;`memptr + 1`|
| `cpd` | `memptr - 1` |
| `cpdr` |  if <code>bc<sub>o</sub></code> and <code>a != (hl<sub>i</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code><br>else:<br>&emsp;`memptr - 1`|
| `add hl,SS`<br>`adc hl,SS`<br>`sbc hl,SS` | <code>hl<sub>i</sub> + 1</code> |
| `add XY,WW` | <code>XY<sub>i</sub> + 1</code> |
| `rld`<br>`rrd` | `hl + 1` |



