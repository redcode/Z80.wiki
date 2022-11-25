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
	</tr>
	<tr>
	</tr>
</table>
