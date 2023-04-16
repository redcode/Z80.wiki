![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Z80%20Test%20Suite%20%282008%29%28Woodmass%2C%20Mark%29.gif)

**Platform:** ZX Spectrum  
**Author:** Woodmass, Mark  
**Release date:** 2008  
**Links:**
[Website](https://web.archive.org/web/20081107093606/http://homepage.ntlworld.com:80/mark.woodmass/),
[Announcement](https://worldofspectrum.org/forums/discussion/20345)  
**Download:**
[tap](https://zxe.io/depot/software/ZX%20Spectrum/Z80%20Test%20Suite%20%282008%29%28Woodmass,%20Mark%29%5B%21%5D.tap)
<sub><sup>(hosted)</sup></sub> -
[tap](https://web.archive.org/web/20130511214919if_/http://homepage.ntlworld.com/mark.woodmass/z80tests.tap)
<sub><sup>(original URL)</sup></sub>

## Description

This suite performs a series of tests to verify the [[MEMPTR]] documents <sup>_([English](https://zxe.io/depot/documents/technical/MEMPTR,%20Esoteric%20Register%20of%20the%20Zilog%20Z80%20CPU%20%282006-03-29%29%28boo_boo%20-%20Kladov,%20Vladimir%29%28en%29%5B%21%5D.txt), [Russian](https://zxe.io/depot/documents/technical/MEMPTR,%20Эзотерический%20Регистр%20Zilog%20Z80%20%282006-03-29%29%28boo_boo%20-%20Kladov,%20Vladimir%29%28ru%29%5B%21%5D.txt))_</sup>, which are spot on, as well as a brief run through several of the `CBh/DDh/FDh` opcode ranges. The test results in the program are compared against those from a [NEC D780C-1](https://www.cpu-world.com/CPUs/Z80/NEC-D780C-1.html) CPU. Simon Conway kindly tested several other Z80 clones, confirming the same results.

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

### GoldStar Z8400A PS

_Tested by Ricardo Martínez Cantero_

![img](https://cdn.discordapp.com/attachments/981509193439780895/1066780796012199996/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066783700261548112/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066783807472152596/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066784175975317634/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066784259152560179/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066784008345768147/imagen.png)

### Mostek MK3880N-4

![img](https://cdn.discordapp.com/attachments/981509193439780895/1066794919303315497/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066794981551001641/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066795036097925171/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066795675846705223/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066798763693318284/imagen.png)
![img](https://cdn.discordapp.com/attachments/981509193439780895/1066798820018618429/imagen.png)
