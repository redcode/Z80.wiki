## MEMPTR or WZ?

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

### Notation

| Symbol | Meaning |
| --- | --- |
| `J/K`    | 8-bit register: `a`, `b`, `c`, `d`, `e`, `h`, `l` or `a`. |
| `SS`     | 16-bit register: `bc`, `de`, `hl` or `sp`. |
| `WW`     | 16-bit register: `bc`, `de`, `ix`, `iy` or `sp`. |
| `XY`     | 16-bit index register: `ix` or `iy`. |
| `U`      | Arithmetic/logical operation: `add`, `adc`, `sub`, `sbc`, `and`, `xor` `or` or `cp`. |
| `V`      | Increment/decrement operation: `inc` or `dec`. |
| `G`      | Rotation/shift operation: `rlc`, `rrc`, `rl`, `rr`, `sla`, `sra`, `sll` or `srl`. |
| `M`      | Bit set/reset operation: `res` or `set`. |
| `Z`      | Condition: `nz`, `z`, `nc`, `c`, `po`, `pe`, `p` or `m`. |
| `N`      | Immediate 3-bit unsigned integer (embedded in the opcode). |
| `BYTE`   | Immediate 8-bit unsigned integer. |
| `OFFSET` | Immediate 8-bit signed integer (added to the index register). |
| `WORD`   | Immediate 16-bit unsigned integer. |
| `i` subfix | Initial/input value of the register or memory address. |
| `o` subfix | Final/output value of the register or memory address. |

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
