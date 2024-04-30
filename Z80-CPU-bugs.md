## Special reset during the HALT state

Tony Brewer [discovered](https://stardot.org.uk/forums/viewtopic.php?p=357136#p357136) a Z80 bug that is present in the real CPU. It can occur if there is a Special Reset when the Z80 is halted. The bug was first found in 2014 without fully realising it is a bug. If you are unfamiliar with the Special Reset, I suggest reading the [Special reset](Z80-Special-Reset) page.

A description and explanation of the Z80 Special Reset when halted bug follows.

Usually the opcode address is incremented and written to PC during M1T1 of the opcode fetch. The term opcode address is used instead of PC because at the end of a branch instruction (jump, call or return) the new branch address is not in PC.

$\overline{\texttt{HALT}}$ goes low on the falling edge of CLK in M1T4 of the `HALT` instruction. $\overline{\texttt{HALT}}$ stops the opcode address (which is the same as PC as `HALT` does not branch) from incrementing so that the same opcode after `HALT` is fetched and ignored again and again until a reset or interrupt occurs.

$\overline{\texttt{RESET}}$ going low causes $\overline{\texttt{HALT}}$ to go high immediately and therefore the address increments as usual after each subsequent opcode or immediate fetch. Thus for multi-byte instructions after `HALT` the first opcode is read twice and it replaces either the correct second opcode or the first immediate byte if there is no prefix.

Instructions such as `LD r,n` load register r with the `LD r,n` opcode instead of n.

Instructions such as `LD rr,nn` load the low reg with the `LD rr,nn` opcode and the high reg with the low immediate byte.

All prefix instructions read the first prefix twice. For `DD/FD` this simply adds 4T to the instruction which otherwise executes correctly.

All `CB XX` instructions are executed as `CB CB` = `SET 1,E` instead of the intended instruction thus corrupting E.

All `ED XX` instructions are executed as `ED ED`, a harmless 8T `NOP`.

Single-byte instructions after `HALT` are not affected by this bug and execute normally if non-branching.

Jumps, calls and returns during which Special Reset occurs do not branch. If preceded by `HALT`, `CALL` pushes an incorrect return address that is one too low and `CALL/DJNZ/JR/JP nn` load the wrong branch address into WZ, which is preserved after the Special Reset takes place as are all registers except PC.

The bug can be studied most easily perhaps by using Visual [Z80 Remix](https://floooh.github.io/visualz80remix/).