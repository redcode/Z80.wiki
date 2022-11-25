<table>
	<tr>
		<th>Assembly</th>
		<th>New MEMPTR value</th>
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
		<td><code>ld a,(bc)</code></td>
		<td><code>bc + 1</code></td>
	</tr>
	<tr>
		<td><code>ld a,(de)</code></td>
		<td><code>de + 1</code></td>
	</tr>
	<tr>
		<td><code>ld a,(WORD)</code></td>
		<td><code>WORD + 1</code></td>
	</tr>
	<tr>
		<td><code>ld (bc),a</code></td>
		<td><code>(a << 8) | (c + 1)</code></td>
	</tr>
	<tr>
		<td><code>ld (de),a</code></td>
		<td><code>(a << 8) | (e + 1)</code></td>
	</tr>
	<tr>
		<td><code>ld (WORD),a</code></td>
		<td><code>(a << 8) | ((WORD + 1) & FFh)</code></td>
	</tr>
	<tr>
		<td>
			<code>ld hl,(WORD)</code><br>
			<code>ld SS,(WORD)</code><br>
			<code>ld XY,(WORD)</code><br>
			<code>ld (WORD),hl</code><br>
			<code>ld (WORD),SS</code><br>
			<code>ld (WORD),XY</code>
		</td>
		<td><code>WORD + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>ex (sp),hl</code><br>
			<code>ex (sp),XY</code>
		</td>
		<td><code>(sp)<sub>i</sub></code></td>
	</tr>
	<tr>
		<td>
			<code>ldir</code><br>
			<code>lddr</code>
		</td>
		<td>
			<i>if</i> <code>(bc<sub>o</sub>)</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code>
		</td>
	</tr>
	<tr>
		<td><code>cpi</code></td>
		<td><code>memptr + 1</code></td>
	</tr>
	<tr>
		<td><code>cpir</code></td>
		<td>
			<i>if</i> <code>bc<sub>o</sub></code> ∧ <code>a != (hl<sub>i</sub>)</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>memptr + 1</code>
		</td>
	</tr>
	<tr>
		<td><code>cpd</code></td>
		<td><code>memptr - 1</code></td>
	</tr>
	<tr>
		<td><code>cpdr</code></td>
		<td>
			<i>if</i> <code>bc<sub>o</sub></code> ∧ <code>a != (hl<sub>i</sub>)</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 1</code><br>
			<i>else</i>:<br>
				&emsp;<code>memptr - 1</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>add hl,SS</code><br>
			<code>adc hl,SS</code><br>
			<code>sbc hl,SS</code>
		</td>
		<td><code>hl<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td><code>add XY,WW</code></td>
		<td><code>XY<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>rld</code><br>
			<code>rrd</code>
		</td>
		<td><code>hl + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>jp WORD</code><br>
			<code>jp Z,WORD</code><br>
			<code>call WORD</code><br>
			<code>call Z,WORD</code>
		</td>
		<td><code>WORD</code></td>
	</tr>
	<tr>
		<td><code>jr OFFSET</code></td>
		<td><code>pc<sub>i</sub> + 2 + OFFSET</code></td>
	</tr>
	<tr>
		<td><code>jr Z,OFFSET</code></td>
		<td>
			<i>if</i> <code>Z</code>:<br>
				&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code>
		</td>
	</tr>
	<tr>
		<td><code>djnz OFFSET</code></td>
		<td>
			<i>if</i> <code>b<sub>o</sub></code>:<br>
				&emsp;<code>pc<sub>i</sub> + 2 + OFFSET</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>ret</code><br>
			<code>reti</code><br>
			<code>retn</code>
		</td>
		<td><code>(sp<sub>i</sub>)</code></td>
	</tr>
	<tr>
		<td><code>ret Z</code></td>
		<td>
			<i>if</i> <code>Z</code>:<br>
				&emsp;<code>(sp<sub>i</sub>)</code>
		</td>
	</tr>
	<tr>
			<td><code>rst N</code></td>
			<td><code>pc<sub>o</sub></code></td>
	</tr>
	<tr>
		<td><code>in a,(BYTE)</code></td>
		<td><code>((a << 8) | BYTE) + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>in J,(c)</code><br>
			<code>in (c)</code><br>
			<code>out (c),J</code><br>
			<code>out (c),0</code>
		</td>
		<td><code>bc + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>ini</code><br>
			<code>inir</code>
		</td>
		<td><code>bc<sub>i</sub> + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>ind</code><br>
			<code>indr</code>
		</td>
		<td><code>bc<sub>i</sub> - 1</code></td>
	</tr>
	<tr>
		<td><code>out (BYTE),a</code></td>
		<td><code>a | ((BYTE + 1) & FFh)</code></td>
	</tr>
	<tr>
		<td>
			<code>outi</code><br>
			<code>otir</code>
		</td>
		<td><code>bc<sub>o</sub> + 1</code></td>
	</tr>
	<tr>
		<td>
			<code>outd</code><br>
			<code>otdr</code>
		</td>
		<td><code>bc<sub>o</sub> - 1</code></td>
	</tr>
</table>

## Reading MEMPTR

```asm
;WZRD is 'slow' WZ read routine
;put instruction to be tested at WZRD0

WZRD:
	DI
WZRD0:
	LD A,(0000H)		;Instruction under test
;
;read WZ[13] immediately after test instruction
;
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	LD D,20H		;D = 1 << 5 = WZ[13] bit mask
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;A = 20H or 00H if WZ[13] = 1 or 0
	LD E,A			;Save WZ[13]
;
;patch JR instruction below
;
	RRCA			;A = 10H or 00H
	RRCA			;A = 08H or 00H
	OR D			;A = 28H or 20H = JR Z or JR NZ opcode
	LD (WZRD2),A		;write opcode
;
;decrement WZ using CPD until WZ[13] flips
;
	LD HL,0			;initialise WZ[12:0] counter to 0
	LD IX,WZRD1		;IX = loop address
WZRD1:
	CPD			;dec HL and WZ
;
;read WZ[13] after decrementing
;
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;NZ or Z if WZ[13] = 1 or 0
WZRD2:
	JR Z,WZRD3		;Or JR NZ,... jump if WZ[13] flipped
	JP (IX)			;loop to WZRD1
;
;WZ[13] flipped so WZ counting has finished
;As HL = !WZ[12:0] invert it and add WZ[13]
;
WZRD3:
	LD A,H
	CPL			;A = WZ[12:8]
	OR E			;A = WZ[13:8]
	LD H,A			;H = WZ[13:8]			
	LD A,L
	CPL			;A = WZ[7:0]
	LD L,A			;HL = WZ[13:0]
	RET
```

```asm
;WZRDF is 'fast' WZ read routine
;put instruction to be tested at WZRDF0
;
WZRDF:
	DI
WZRDF0:
	LD A,(0000H)		;Instruction under test
;
;read WZ[13] immediately after test instruction
;
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	LD D,20H		;D = 1 << 5 = WZ[13] bit mask
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;A = 20H or 00H if WZ[13] = 1 or 0
	LD E,A			;Save WZ[13]
;
;patch JR instructions below
;
	RRCA			;A = 10H or 00H
	RRCA			;A = 08H or 00H
	OR D			;A = 28H or 20H = JR Z or JR NZ opcode
	LD (WZRDF2),A		;write opcode 1
	XOR 08H			;A = 20H or 28H = JR NZ or JR Z opcode
	LD (WZRDF5),A		;write opcode 2
;
;decrement WZ using block of CPD instructions until WZ[13] flips
;block size = 25 but could be changed as desired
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
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;NZ or Z if WZ[13] = 1 or 0
WZRDF2:
	JR Z,WZRDF3		;Or JR NZ,... jump if WZ[13] flipped
	JP (IX)			;loop to WZRDF1
;
;WZ[13] flipped during CPD block
;increment WZ until WZ[13] flips back
;
WZRDF3:
	LD IX,WZRDF4		;IX = loop address
WZRDF4:
	CPI			;inc HL and WZ
;
;read WZ[13] after incrementing
;
	BIT 0,(HL)		;F[5] = WZ[13] {F[3] = WZ[11]}
	PUSH AF
	POP BC			;C[5] = WZ[13]
	LD A,C
	AND D			;NZ or Z if WZ[13] = 1 or 0
WZRDF5:
	JR NZ,WZRDF6		;Or JR Z,... jump if WZ[13] flipped
	JP (IX)			;loop to WZRDF4
;
;WZ[13] flipped so WZ counting has finished
;As HL = !WZ[12:0] invert it and add WZ[13]
;
WZRDF6:
	LD A,H
	CPL			;A = WZ[12:8]
	OR E			;A = WZ[13:8]
	LD H,A			;H = WZ[13:8]			
	LD A,L
	CPL			;A = WZ[7:0]
	LD L,A			;HL = WZ[13:0]
	RET
```