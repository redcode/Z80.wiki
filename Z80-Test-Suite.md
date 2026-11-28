![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20Test%20Suite%20%282008%29%28Woodmass%2C%20Mark%29.gif)

**Platform:** ZX Spectrum  
**Author:** Woodmass, Mark  
**License:** GPLv2

<table>
	<tr>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>2023-04-18</td>
		<td><a href="https://discord.com/channels/654774470652723220/689220116801650811/1097939313095868567">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/Z80%20Test%20Suite%20%282023-04-18%29%28Woodmass,%20Mark%29%28Sources%29%5B%21%5D.zip">zip (sources)</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/1097939312668057640/z80tests_src.zip">zip (sources)</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>2008</td>
		<td>
			<a href="https://web.archive.org/web/20081107093606/http://homepage.ntlworld.com:80/mark.woodmass/">Website</a>,
			<a href="https://worldofspectrum.org/forums/discussion/20345">Announcement</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://web.archive.org/web/20130511214919id_/http://homepage.ntlworld.com/mark.woodmass/z80tests.tap">tap</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
</table>

## Description

_Z80 Test Suite_ performs a series of tests to verify the [[MEMPTR]] documents <sup>_([English](https://zxe.io/depot/documents/technical/Kladov,%20Vladimir%3B%20Lomakin,%20Stanislav/MEMPTR,%20Esoteric%20Register%20of%20the%20Zilog%20Z80%20CPU%20%282006-03-29%29%28Kladov,%20Vladimir%3B%20Lomakin,%20Stanislav%29%28en%29%5B%21%5D.txt), [Russian](https://zxe.io/depot/documents/technical/Kladov,%20Vladimir%3B%20Lomakin,%20Stanislav/MEMPTR,%20Эзотерический%20Регистр%20Zilog%20Z80%20%282006-03-29%29%28Kladov,%20Vladimir%3B%20Lomakin,%20Stanislav%29%28ru%29%5B%21%5D.txt))_</sup>, which are spot on, as well as a flags test that walks the full `CBh`/`DDh`/`FDh` opcode ranges and checks the flags only, ignoring the registers. Unlike the [[Zilog Z80 CPU Test Suite]] and the [[Z80 Instruction Set Exerciser]], which exercise only the CPU, the flags test reads parts of the ZX Spectrum ROM. Emulator authors who run the suite in a test harness that does not emulate the whole machine must therefore supply the ROM. The test results in the program are compared against those from a [NEC D780C-1](https://www.cpu-world.com/CPUs/Z80/NEC-D780C-1.html) CPU. Simon Conway kindly tested several other Z80 clones, confirming the same results.

## Expected results

<table>
	<tr>
		<td>Flags test</td>
		<td>MEMPTR test</td>
	</tr>
	<tr>
		<td valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Flags.gif"/></td>
		<td valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20MEMPTR.gif"/></td>
	</tr>
</table>

## Results on real hardware

### GoldStar Z8400APS / ZX Spectrum 48K Issue 3B (recreated)

[_Tested by Ricardo Martínez Cantero_](https://discord.com/channels/848534208129138738/981509193439780895/1066780796435837058)

![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20Flags%20%5B1%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20Flags%20%5B2%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20Flags%20%5B3%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20MEMPTR%20%5B1%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20MEMPTR%20%5B2%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D%20MEMPTR%20%5B3%20of%203%5D.png)

### Mostek MK3880N-4 / ZX Spectrum 48K Issue 3B (recreated)

[_Tested by Ricardo Martínez Cantero_](https://discord.com/channels/848534208129138738/981509193439780895/1066794919571763220)

![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20Flags%20%5B1%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20Flags%20%5B2%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20Flags%20%5B3%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20MEMPTR%20%5B1%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20MEMPTR%20%5B2%20of%203%5D.png)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20Mostek%20MK3880N-4%7D%20MEMPTR%20%5B3%20of%203%5D.png)

### MME 80A-CPU / Profi

[_Tested by azesmbog_](https://discord.com/channels/848534208129138738/848659427527360563/930131055376212009)

![img](https://zxe.io/depot/testing/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2022-01-10%7D%7Bazesmbog%7D%7BProfi%3B%20CPU%20MME%2080A-CPU%7D.png)