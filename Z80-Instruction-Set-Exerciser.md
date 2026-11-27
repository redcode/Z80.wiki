**Platform:** CP/M  
**Author:** Cringle, Frank D.  
**Links:** [FTP](ftp://ftp.ping.de/pub/misc/emulators)  

<table>
	<tr>
		<th>Yaze version</th>
		<th>Release date</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>v1.14</td>
		<td>2004-04-23</td>
		<td>
			<a href="https://zxe.io/depot/software/POSIX/Yaze%20v1.14%20%282004-04-23%29%28Cringle,%20Frank%20D.%29%28Sources%29%5B%21%5D.tar.gz">tar.gz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="ftp://ftp.ping.de/pub/misc/emulators/yaze-1.14.tar.gz">tar.gz</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.13</td>
		<td>2004-01-25</td>
		<td>
			<a href="https://zxe.io/depot/software/POSIX/Yaze%20v1.13%20%282004-01-25%29%28Cringle,%20Frank%20D.%29%28Sources%29%5B%21%5D.tar.gz">tar.gz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="ftp://ftp.ping.de/pub/misc/emulators/yaze-1.13.tar.gz">tar.gz</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.12</td>
		<td>2004-01-13</td>
		<td>
			<a href="https://zxe.io/depot/software/POSIX/Yaze%20v1.12%20%282004-01-13%29%28Cringle,%20Frank%20D.%29%28Sources%29%5B%21%5D.tar.gz">tar.gz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="ftp://ftp.ping.de/pub/misc/emulators/yaze-1.12.tar.gz">tar.gz</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.10</td>
		<td>1998-01-28</td>
		<td>
			<a href="https://zxe.io/depot/software/POSIX/Yaze%20v1.10%20%281998-01-28%29%28Cringle,%20Frank%20D.%29%28Sources%29%5B%21%5D.tar.gz">tar.gz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="ftp://ftp.ping.de/pub/misc/emulators/yaze-1.10.tar.gz">tar.gz</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
</table>


## Description

The *Z80 Instruction Set Exerciser* is a pair of CP/M programs, `zexall` and `zexdoc`, distributed with Frank Cringle's Yaze emulator. Each one cycles every instruction through a sequence of machine states (a 2-byte memory operand together with the IY, IX, HL, DE, BC, AF and SP registers), executes the instruction under test, and accumulates a 32-bit CRC over the resulting state, comparing it with a value obtained on a real Z80. The two programs differ only in the flag bits they check: `zexdoc` restricts itself to the documented flags, whereas `zexall` checks all of them.

## Expected results

```
Z80 instruction exerciser
<adc,sbc> hl,<bc,de,hl,sp>....  OK
add hl,<bc,de,hl,sp>..........  OK
add ix,<bc,de,ix,sp>..........  OK
add iy,<bc,de,iy,sp>..........  OK
aluop a,nn....................  OK
aluop a,<b,c,d,e,h,l,(hl),a>..  OK
aluop a,<ixh,ixl,iyh,iyl>.....  OK
aluop a,(<ix,iy>+1)...........  OK
bit n,(<ix,iy>+1).............  OK
bit n,<b,c,d,e,h,l,(hl),a>....  OK
cpd<r>........................  OK
cpi<r>........................  OK
<daa,cpl,scf,ccf>.............  OK
<inc,dec> a...................  OK
<inc,dec> b...................  OK
<inc,dec> bc..................  OK
<inc,dec> c...................  OK
<inc,dec> d...................  OK
<inc,dec> de..................  OK
<inc,dec> e...................  OK
<inc,dec> h...................  OK
<inc,dec> hl..................  OK
<inc,dec> ix..................  OK
<inc,dec> iy..................  OK
<inc,dec> l...................  OK
<inc,dec> (hl)................  OK
<inc,dec> sp..................  OK
<inc,dec> (<ix,iy>+1).........  OK
<inc,dec> ixh.................  OK
<inc,dec> ixl.................  OK
<inc,dec> iyh.................  OK
<inc,dec> iyl.................  OK
ld <bc,de>,(nnnn).............  OK
ld hl,(nnnn)..................  OK
ld sp,(nnnn)..................  OK
ld <ix,iy>,(nnnn).............  OK
ld (nnnn),<bc,de>.............  OK
ld (nnnn),hl..................  OK
ld (nnnn),sp..................  OK
ld (nnnn),<ix,iy>.............  OK
ld <bc,de,hl,sp>,nnnn.........  OK
ld <ix,iy>,nnnn...............  OK
ld a,<(bc),(de)>..............  OK
ld <b,c,d,e,h,l,(hl),a>,nn....  OK
ld (<ix,iy>+1),nn.............  OK
ld <b,c,d,e>,(<ix,iy>+1)......  OK
ld <h,l>,(<ix,iy>+1)..........  OK
ld a,(<ix,iy>+1)..............  OK
ld <ixh,ixl,iyh,iyl>,nn.......  OK
ld <bcdehla>,<bcdehla>........  OK
ld <bcdexya>,<bcdexya>........  OK
ld a,(nnnn) / ld (nnnn),a.....  OK
ldd<r> (1)....................  OK
ldd<r> (2)....................  OK
ldi<r> (1)....................  OK
ldi<r> (2)....................  OK
neg...........................  OK
<rrd,rld>.....................  OK
<rlca,rrca,rla,rra>...........  OK
shf/rot (<ix,iy>+1)...........  OK
shf/rot <b,c,d,e,h,l,(hl),a>..  OK
<set,res> n,<bcdehl(hl)a>.....  OK
<set,res> n,(<ix,iy>+1).......  OK
ld (<ix,iy>+1),<b,c,d,e>......  OK
ld (<ix,iy>+1),<h,l>..........  OK
ld (<ix,iy>+1),a..............  OK
ld (<bc,de>),a................  OK
Tests complete
```