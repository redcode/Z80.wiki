| Assembly | New MEMPTR value
| -------- | --- |
| `ld J,(XY+OFFSET)`<br>`ld (XY+OFFSET),K`<br>`ld (XY+OFFSET),BYTE`<br>`U [a,](XY+OFFSET)`<br>`V (XY+OFFSET)`<br>`G (XY+OFFSET)`<br>`G (XY+OFFSET),K`<br>`bit N,(XY+OFFSET)`<br>`M N,(XY+OFFSET)`<br>`M N,(XY+OFFSET),K` | `XY + OFFSET` |
| `ld a,(bc)` | `bc + 1` |
| `ld a,(de)` | `de + 1` |
| `ld a,(WORD)` | `WORD + 1` |
| `ld (bc),a` | `(a << 8) \| (c + 1)` |
| `ld (de),a` | `(a << 8) \| (e + 1)` |
| `ld (WORD),a` | `(a << 8) \| ((WORD + 1) & FFh)` |
| `ld hl,(WORD)`<br>`ld SS,(WORD)`<br>`ld XY,(WORD)`<br>`ld (WORD),hl`<br>`ld (WORD),SS`<br>`ld (WORD),XY` | `WORD + 1` |
| `ex (sp),hl`<br>`ex (sp),XY` | <code>(sp)<sub>i</sub></code> |
| `ldir`<br>`lddr` | _if_ <code>(bc<sub>o</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code> |
| `cpi` | `memptr + 1` |
| `cpir` | _if_ <code>bc<sub>o</sub></code> ∧ <code>a != (hl<sub>i</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code><br>_else_:<br>&emsp;`memptr + 1`|
| `cpd` | `memptr - 1` |
| `cpdr` |  _if_ <code>bc<sub>o</sub></code> ∧ <code>a != (hl<sub>i</sub>)</code>:<br>&emsp;<code>pc<sub>i</sub> + 1</code><br>_else_:<br>&emsp;`memptr - 1`|
| `add hl,SS`<br>`adc hl,SS`<br>`sbc hl,SS` | <code>hl<sub>i</sub> + 1</code> |
| `add XY,WW` | <code>XY<sub>i</sub> + 1</code> |
| `rld`<br>`rrd` | `hl + 1` |
| `jp WORD`<br>`jp Z,WORD`<br>`call WORD`<br>`call Z,WORD` | `WORD` |
| `jr OFFSET` | <code>pc<sub>i</sub> + 2 + OFFSET</code> |
| `jr Z,OFFSET` | _if_ `Z`:<br>&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code> |
| `djnz OFFSET` | _if_ <code>b<sub>o</sub></code>:<br>&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code> |
| `ret`<br>`reti`<br>`retn` | <code>(sp<sub>i</sub>)</code> |
| `ret Z` | _if_ `Z`:<br>&emsp;<code>(sp<sub>i</sub>)</code> |
| `rst N` | <code>pc<sub>o</sub></code> |
| `in a,(BYTE)` | `((a << 8) \| BYTE) + 1` |
| `in J,(c)`<br>`in (c)`<br>`out (c),J`<br>`out (c),0` | `bc + 1` |
| `ini`<br>`inir` | <code>bc<sub>i</sub> + 1</code> |
| `ind`<br>`indr` | <code>bc<sub>i</sub> - 1</code> |
| `out (BYTE),a` | `a \| ((BYTE + 1) & FFh)` |
| `outi`<br>`otir` | <code>bc<sub>o</sub> + 1</code> |
| `outd`<br>`otdr` | <code>bc<sub>o</sub> - 1</code> |



