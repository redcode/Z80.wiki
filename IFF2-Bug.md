**Platform:** ZX Spectrum  
**Author:** Woodmass, Mark

<table>
	<tr>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>2023-04-30</td>
		<td>
			<a href="https://discord.com/channels/654774470652723220/689220116801650811/1102196469508878451">Discord post 1</a>,
			<a href="https://discord.com/channels/654774470652723220/689220116801650811/1102196494242693171">Discord post 2</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap">tap</a>,
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass%2C%20Mark%29%5B%21%5D.z80">z80</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/1102196493898747914/iff2bug.tap">tap</a>,
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/1102196469580169266/iff2bug.z80">z80</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>2021-11-26</td>
		<td><a href="https://discord.com/channels/654774470652723220/689220116801650811/913712318565720074">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/IFF2%20Bug%20%282021-11-26%29%28Woodmass%2C%20Mark%29%5B%21%5D.szx">szx</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/913712318368600114/iff2bug.zip">zip</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>2021-09-19</td>
		<td><a href="https://discord.com/channels/654774470652723220/654774470652723223/889213941090234438">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/IFF2%20Bug%20%282021-09-19%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/654774470652723223/889213940565938186/iff2bug.zip">zip</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>2012-08-16 <sup><i>(unreleased, provided by the author)</i></sup></td>
		<td>
			<a href="https://discord.com/channels/654774470652723220/689220116801650811/817115942260572200">Discord post 1</a>,
			<a href="https://discord.com/channels/654774470652723220/689220116801650811/887316429458796574">Discord post 2</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/IFF2%20Bug%20%282012-08-16%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/817115942097518672/iff2bug.tap">tap</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
</table>

## Expected results


<table>
	<tr>
		<td>2021/2023 versions</td>
		<td>2012 version</td>
	</tr>
	<tr>
		<td><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/IFF2%20Bug%20%282021-09-19%29%28Woodmass%2C%20Mark%29.gif"></td>
		<td><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/IFF2%20Bug%20%282012-08-16%29%28Woodmass%2C%20Mark%29.gif"></td>
	</tr>
</table>

## Results on real hardware

### 2023-04-30 version: GSS Z8400APS/8511 / ZX Spectrum + 128K (ES Version 2-1, ULA 7K010E5)

[_Tested by Marta Sevillano Mancilla_](https://discord.com/channels/654774470652723220/689220116801650811/1183803763169972305)

The test fails because it requires 48K timings and the testing machine has 128K timings.

![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-12-11%7D%7BSevillano%20Mancilla,%20Marta%7D%7BZX%20Spectrum%20+%20128K%20ES%20Version%202-1%3B%20CPU%20GSS%20Z8400APS%3B%20ULA%207K010E5%7D%2048K%20mode.jpg)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-12-11%7D%7BSevillano%20Mancilla,%20Marta%7D%7BZX%20Spectrum%20+%20128K%20ES%20Version%202-1%3B%20CPU%20GSS%20Z8400APS%3B%20ULA%207K010E5%7D%20128K%20mode.jpg)

### 2023-04-30 version: Zilog Z8400APS/8622 / ZX Spectrum +2 (ES Z70500 Iss 3)

[_Tested by Marta Sevillano Mancilla_](https://discord.com/channels/654774470652723220/689220116801650811/1183834634233053284)

The test fails because it requires 48K timings and the testing machine has +2 timings.

![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-12-11%7D%7BSevillano%20Mancilla,%20Marta%7D%7BZX%20Spectrum%20+2%20ES%20Z70500%20Iss%203%3B%20CPU%20Zilog%20Z8400APS%7D%2048K%20mode.jpg)
![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282023-04-30%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-12-11%7D%7BSevillano%20Mancilla,%20Marta%7D%7BZX%20Spectrum%20+2%20ES%20Z70500%20Iss%203%3B%20CPU%20Zilog%20Z8400APS%7D%20128K%20mode.jpg)

### 2021-09-19 version: ST Z84C00AB6 / ZX Spectrum 48K Issue 3B (recreated)

_Tested by Ricardo Martínez Cantero_

Loaded with DivMMC:  
![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282021-09-19%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2022-06-21%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20ST%20Z84C00AB6%7D%20%231%20loaded%20with%20DivMMC.png)

Loaded with MaxDuino:  
![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282021-09-19%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2022-06-21%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20ST%20Z84C00AB6%7D%20%232%20loaded%20with%20MaxDuino.png)

### 2012-08-16 version: GoldStar Z8400APS / ZX Spectrum 48K Issue 3B (recreated)

[_Tested by Ricardo Martínez Cantero_](https://discord.com/channels/848534208129138738/981509193439780895/1066776930306768936)

![img](https://zxe.io/depot/testing/ZX%20Spectrum/IFF2%20Bug%20%282012-08-16%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-01-22%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%2048K%20Issue%203B%20%28recreated%29%3B%20CPU%20GoldStar%20Z8400APS%7D.png)
