The Z80 CPU contains an internal 16-bit register pair that is not part of the programmer's model and is used for intermediate address and data calculations. Two of its bits become visible indirectly: after executing `bit N,(hl)`, flags XF and YF are copied from MEMPTR bits 11 and 13.

It is known by two names. **MEMPTR** was coined by **Martin Korth (nocash)** in his [Nocash ZX81 Docs](http://web.archive.org/web/20060429025009/http://work.de:80/nocash/zxdocs.htm), which contained a preliminary description of the register. **WZ** comes from the analogous internal register of the [Intel 8080](https://en.wikipedia.org/wiki/Intel_8080), shown under that name in [Rodnay Zaks](https://en.wikipedia.org/wiki/Rodnay_Zaks)' book [Programming the Z80](https://archive.org/details/Programming_the_Z-80_2nd_Edition_1980_Rodnay_Zaks) and other texts derived from [IBM documentation](https://zxe.io/depot/documents/technical/Intel/Intel%208080%20Microcomputer%20Systems%20User%27s%20Manual%20%281975-09%29%28Intel%29%28%2398-153B%29%28en%29.pdf); it does not appear in Zilog's official documentation. Both names are in use and the community is divided over which is more correct; this wiki uses MEMPTR.

## History

Although the register itself was known, the rules by which each instruction sets it were not. They were worked out in 2006 in a [discussion](https://zxpress.ru/zxnet/zxnet.pc/5909) on the zxnet.pc [FidoNet](https://en.wikipedia.org/wiki/FidoNet) echo, which was [gated to the zx-pk.ru forum](https://zx-pk.ru/threads/2506-komanda-bit-n-(hl).html). Started by **Stanislav Lomakin (boo_boo)**, it brought together the emulator authors **Vladimir Kladov** ([EmuZWin](http://f0460945.xsph.ru/apps/EmuZ/EmuZWin_Eng.htm)) and **SMT** (Unreal Speccy), and several owners of real hardware who ran the tests on actual Z80 chips: **Wlodek**, **Roman Chunin (CHRV)**, **Andreas Kaiser (icebear)**, **Aleksandr Molodtsov (molodcov_alex)** and **Yuriy Vasin (goodboy)**. The results were [published](https://zx-pk.ru/showpost.php?p=43688) by Lomakin on 2006-03-29 in [`memptr_win.txt`](https://zx-pk.ru/attachment.php?attachmentid=2984) and [translated](https://zx-pk.ru/showpost.php?p=43800) by Kladov as [`memptr_eng.txt`](https://zx-pk.ru/attachment.php?attachmentid=2989), refining the preliminary description that Korth had left.

The key that made the whole register readable was the discovery that `cpi` increments MEMPTR and `cpd` decrements it. By running `cpd` in a loop and watching the borrow out of the high bits (through XF/YF after `bit N,(hl)`) it is possible to recover the 14 low bits, and therefore to determine the rule by which any instruction sets the register; see the reading routines below.

The exposure is not a deliberate feature: Lomakin concluded that the Z80 designers either miswired the flag source of `bit N,(hl)` or accidentally exposed part of a purely internal temporary register.


## Instructions affecting MEMPTR

The following table shows the instructions that affect the state of the MEMPTR register and how its value is modified:

<table>
	<tr>
		<th>Instruction</th>
		<th>New value of MEMPTR</th>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#ld-jxyoffset"><code>ld J,(XY+OFFSET)</code></a><br>
			<a href="Instruction-set#ld-xyoffsetk"><code>ld (XY+OFFSET),K</code></a><br>
			<a href="Instruction-set#ld-xyoffsetbyte"><code>ld (XY+OFFSET),BYTE</code></a><br>
			<a href="Instruction-set#u-axyoffset"><code>U [a,](XY+OFFSET)</code></a><br>
			<a href="Instruction-set#v-xyoffset"><code>V (XY+OFFSET)</code></a><br>
			<a href="Instruction-set#g-xyoffset"><code>G (XY+OFFSET)</code></a><br>
			<a href="Instruction-set#g-xyoffsetk"><code>G (XY+OFFSET),K</code></a><br>
			<a href="Instruction-set#bit-nxyoffset"><code>bit N,(XY+OFFSET)</code></a><br>
			<a href="Instruction-set#m-nxyoffset"><code>M N,(XY+OFFSET)</code></a><br>
			<a href="Instruction-set#m-nxyoffsetk"><code>M N,(XY+OFFSET),K</code></a>
		</td>
		<td><code>XY + OFFSET</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-abc"><code>ld a,(bc)</code></a></td>
		<td><code>bc + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-ade"><code>ld a,(de)</code></a></td>
		<td><code>de + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-aword"><code>ld a,(WORD)</code></a></td>
		<td><code>WORD + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-bca"><code>ld (bc),a</code></a></td>
		<td><code>(a << 8) | (c + 1)</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-dea"><code>ld (de),a</code></a></td>
		<td><code>(a << 8) | (e + 1)</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ld-worda"><code>ld (WORD),a</code></a></td>
		<td><code>(a << 8) | ((WORD + 1) & FFh)</code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#ld-hlword"><code>ld hl,(WORD)</code></a><br>
			<a href="Instruction-set#ld-ssword-1"><code>ld SS,(WORD)</code></a><br>
			<a href="Instruction-set#ld-xyword-1"><code>ld XY,(WORD)</code></a><br>
			<a href="Instruction-set#ld-wordhl"><code>ld (WORD),hl</code></a><br>
			<a href="Instruction-set#ld-wordss"><code>ld (WORD),SS</code></a><br>
			<a href="Instruction-set#ld-wordxy"><code>ld (WORD),XY</code></a>
		</td>
		<td><code>WORD + 1</code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#ex-sphl"><code>ex (sp),hl</code></a><br>
			<a href="Instruction-set#ex-spxy"><code>ex (sp),XY</code></a>
		</td>
		<td><code>(sp)<sub>i</sub></code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#ldir"><code>ldir</code></a><br>
			<a href="Instruction-set#lddr"><code>lddr</code></a>
		</td>
		<td>
			<i>if</i> <code>bc<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#cpi"><code>cpi</code></a></td>
		<td><code>memptr + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#cpir"><code>cpir</code></a></td>
		<td>
			<i>if</i> <code>bc<sub>o</sub></code> ∧ <code>a</code> ≠ <code>(hl<sub>i</sub>)</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>memptr + 1</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#cpd"><code>cpd</code></a></td>
		<td><code>memptr - 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#cpdr"><code>cpdr</code></a></td>
		<td>
			<i>if</i> <code>bc<sub>o</sub></code> ∧ <code>a</code> ≠ <code>(hl<sub>i</sub>)</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>memptr - 1</code>
		</td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#add-hlss"><code>add hl,SS</code></a><br>
			<a href="Instruction-set#adc-hlss"><code>adc hl,SS</code></a><br>
			<a href="Instruction-set#sbc-hlss"><code>sbc hl,SS</code></a>
		</td>
		<td><code>hl<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#add-xyww"><code>add XY,WW</code></a></td>
		<td><code>XY<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#rld"><code>rld</code></a><br>
			<a href="Instruction-set#rrd"><code>rrd</code></a>
		</td>
		<td><code>hl + 1</code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#jp-word"><code>jp WORD</code></a><br>
			<a href="Instruction-set#jp-zword"><code>jp Z,WORD</code></a><br>
			<a href="Instruction-set#call-word"><code>call WORD</code></a><br>
			<a href="Instruction-set#call-zword"><code>call Z,WORD</code></a>
		</td>
		<td><code>WORD</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#jr-offset"><code>jr OFFSET</code></a></td>
		<td><code>pc<sub>i</sub> + 2 + OFFSET</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#jr-zoffset"><code>jr Z,OFFSET</code></a></td>
		<td>
			<i>if</i> <code>Z</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#djnz-offset"><code>djnz OFFSET</code></a></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code>
		</td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#ret"><code>ret</code></a><br>
			<a href="Instruction-set#reti-and-retn"><code>reti</code></a><br>
			<a href="Instruction-set#reti-and-retn"><code>retn</code>
		</td>
		<td><code>(sp<sub>i</sub>)</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ret-z"><code>ret Z</code></a></td>
		<td>
			<i>if</i> <code>Z</code>:<br>
				&emsp;<code>(sp<sub>i</sub>)</code>
		</td>
	</tr>
	<tr>
			<td><a href="Instruction-set#rst-n"><code>rst N</code></a></td>
			<td><code>pc<sub>o</sub></code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#in-abyte"><code>in a,(BYTE)</code></a></td>
		<td><code>((a<sub>i</sub> << 8) | BYTE) + 1</code></td>
	</tr>
	<tr>
		<td>
			<a href="Instruction-set#in-jc"><code>in J,(c)</code></a><br>
			<a href="Instruction-set#in-c"><code>in (c)</code></a><br>
			<a href="Instruction-set#out-cj"><code>out (c),J</code></a><br>
			<a href="Instruction-set#out-c0"><code>out (c),0</code></a>
		</td>
		<td><code>bc + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ini"><code>ini</code></a><br></td>
		<td><code>bc<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#inir"><code>inir</code></a></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>bc<sub>i</sub> + 1</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#ind"><code>ind</code></a><br></td>
		<td><code>bc<sub>i</sub> - 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#indr"><code>indr</code></a></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>bc<sub>i</sub> - 1</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#out-bytea"><code>out (BYTE),a</code></a></td>
		<td><code>(a << 8) | ((BYTE + 1) & FFh)</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#outi"><code>outi</code></a><br></td>
		<td><code>bc<sub>o</sub> + 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#otir"><code>otir</code></a></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>bc<sub>o</sub> + 1</code>
		</td>
	</tr>
	<tr>
		<td><a href="Instruction-set#outd"><code>outd</code></a><br></td>
		<td><code>bc<sub>o</sub> - 1</code></td>
	</tr>
	<tr>
		<td><a href="Instruction-set#otdr"><code>otdr</code></a></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>bc<sub>o</sub> - 1</code>
		</td>
	</tr>
</table>

## Reading MEMPTR

### Slow reading routine

This routine was originally [posted](https://stardot.org.uk/forums/viewtopic.php?p=211961#p211961) by Tony Brewer on stardot.

```assembly
;
;WZRD is 'slow' routine that reads WZ[13:0]
;place instruction to be tested at WZRD0
;or use JP (IX) / JP (IY) to jump to WZRD
;after test instruction if it is elsewhere

WZRD:
	DI
WZRD0:
	LD A,(3456H)		;instruction under test
	NOP			;allow for 4-byte instruction
;
;read WZ[13] immediately after test instruction
;
	BIT 0,(HL)		;F[5] = WZ[13], F[3] = WZ[11]
	LD D,20H		;D = 1 << 5 = WZ[13] bit mask
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;A = 20H or 00H if WZ[13] = 1 or 0
	LD E,A			;save WZ[13]
;
;patch JR instruction below
;
	RRCA			;A = 10H or 00H
	RRCA			;A = 08H or 00H
	OR D			;A = 28H or 20H = JR Z or JR NZ opcode
	LD HL,WZRD2
	LD (HL),A		;write opcode
;
;find WZ[12:0] by using following method:
;decrement WZ using CPD until WZ[13] flips
;
	LD HL,0			;initialise WZ[12:0] counter to 0
	LD IX,WZRD1		;IX = loop address
WZRD1:
	CPD			;dec HL and WZ
;
;read WZ[13] after decrementing
;
	BIT 0,(HL)		;F[5] = WZ[13], F[3] = WZ[11]
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;NZ or Z if WZ[13] = 1 or 0
WZRD2:
	JR Z,WZRD3		;or JR NZ,... jump if WZ[13] flipped
	JP (IX)			;loop to WZRD1
;
;WZ[13] flipped so WZ[12:0] counting finished
;invert HL = !WZ[12:0] and add WZ[13]
;
WZRD3:
	LD A,H
	CPL
	OR E
	LD H,A			;H = WZ[13:8]			
	LD A,L
	CPL
	LD L,A			;HL = WZ[13:0]
	RET
```

### Fast reading routine

This routine was originally [posted](https://stardot.org.uk/forums/viewtopic.php?p=212364#p212364) by Tony Brewer on stardot.

N.B. WZRDF1 and WZRDF2 must be in the same 256-byte page (high byte of address the same).

```assembly
;
;WZRDF is 'fast' routine that reads WZ[13:0]
;place instruction to be tested at WZRDF0
;or use JP (IX) / JP (IY) to jump to WZRDF
;after test instruction if it is elsewhere
;
WZRDF:
	DI
WZRDF0:
	LD A,(3456H)		;instruction under test
	NOP			;allow for 4-byte instruction
;
;read WZ[13] immediately after test instruction
;
	BIT 0,(HL)		;F[5] = WZ[13], F[3] = WZ[11]
	LD D,20H		;D = 1 << 5 = WZ[13] bit mask
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;A = 20H or 00H if WZ[13] = 1 or 0
	LD E,A			;save WZ[13]
;
;patch JR instruction below
;
	RRCA			;A = 10H or 00H
	RRCA			;A = 08H or 00H
	OR D			;A = 28H or 20H = JR Z or JR NZ opcode
	XOR 08H			;A = 20H or 28H = JR NZ or JR Z opcode
	LD HL,WZRDF4
	LD (HL),A		;write JR opcode
;
;find WZ[12:0] by using following method:
;decrement WZ using block of 25 CPDs until WZ[13] flips
;
	LD HL,0FFFFH		;initialise WZ[12:0] counter to -1
	LD IX,WZRDF1		;IX = loop address
WZRDF1:
	CPD			;dec HL and WZ for each CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
	CPD
;
;read WZ[13] after decrementing
;
	BIT 0,(HL)		;F[5] = WZ[13], F[3] = WZ[11]
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D
	XOR E			;A = 20H if WZ[13] flipped, else A = 00H
	ADD A,A			;A = 40H or 00H
;
	DB 0DDH
	ADD A,L			;ADD A,IXL
	DB 0DDH
	LD L,A			;LD IXL,A
;
	JP (IX)			;jump to WZRDF1 or WZRDF1+40H = WZRDF2
;
;WZRDF1 & WZRDF2 must be in same 256-byte page!
;i.e. high byte of address is same for both
;
;WZ[13] flipped during CPD block
;increment WZ until WZ[13] flips back
;
WZRDF2:
	LD IX,WZRDF3		;IX = loop address
WZRDF3:
	CPI			;inc HL and WZ
;
;read WZ[13] after incrementing
;
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;NZ or Z if WZ[13] = 1 or 0
WZRDF4:
	JR NZ,WZRDF5		;or JR Z,... jump if WZ[13] flipped
	JP (IX)			;jump to WZRDF3
;
;WZ[13] flipped so WZ[12:0] counting finished
;invert HL = !WZ[12:0] and add WZ[13]
;
WZRDF5:
	LD A,H
	CPL
	OR E
	LD H,A			;H = WZ[13:8]			
	LD A,L
	CPL
	LD L,A			;HL = WZ[13:0]
	RET
```

## Tests
