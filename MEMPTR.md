<table>
	<tr>
		<th>Assembly</th>
		<th>New MEMPTR value</th>
	</tr>
	<tr>
		<td>
			<code>ld J,(XY+OFFSET)</code><br>
			<code>ld (XY+OFFSET),K</code><br>
			<code>ld (XY+OFFSET),BYTE</code><br>
			<code>U [a,](XY+OFFSET)</code><br>
			<code>V (XY+OFFSET)</code><br>
			<code>G (XY+OFFSET)</code><br>
			<code>G (XY+OFFSET),K</code><br>
			<code>bit N,(XY+OFFSET)</code><br>
			<code>M N,(XY+OFFSET)</code><br>
			<code>M N,(XY+OFFSET),K</code>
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
