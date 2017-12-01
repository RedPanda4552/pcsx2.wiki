# The things to look into
* [SPU Sample Rate](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#spu-sample-rate)
* [Forcing 4:3 would be a nice QoL improvement](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#forcing-43-would-be-a-nice-qol-improvement)
* [Literally unbreak SIO](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#literally-unbreak-sio)
    * [Update: The FF 8 Pocketstation problem](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#update-the-ff-8-pocketstation-problem)
    * [Update 2: The FF 8 problem DNE on PSX](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#update-2-the-ff-8-problem-dne-on-psx)
* [DMA 3 x 10^99](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#dma-3-x-1099)
* [PGIF FIFO is a waterfall](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#pgif-fifo-is-a-waterfall)
* [Why is VIF having a field day](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#why-is-vif-having-a-field-day)
* [GS HW, perhaps within the next decade or so?](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#gs-hw-perhaps-within-the-next-decade-or-so)

***

## SPU sample rate
The PS2 sample rate for audio is 48000 Hz, PSX is 44100 Hz. An adjustment needs to be made to fix pitch shift in PSX games. Note that Spu2-X does make somewhat frequently make use of local vars and magic numbers relating to sample rate, so this may be a bit of an overhaul to centralize the rate and make it adjustable. The plugin doesn't seem to respond to sample rate changes in real time, so a plugin close/open in the PCSX2 core is likely a requirement for this.

## Forcing 4:3 would be a nice QoL improvement
Very few PSX titles are known to support 16:9. Adding a checkbox to the GS window that overrides the set aspect ratio and forces 4:3 would be convenient for those who play PS2 games in 16:9 but don't want to have to switch to 4:3 for PSX games each time.

## Literally unbreak SIO
PSX titles exist that despite having SIO interrupts _functioning_, are not able to interface with PSX memcards still. Need to figure out what is at the core of this. Data values being plugged into SIO that haven't been discovered yet? PCSX2's SIO implementation is almost entirely based on SIO2 and not SIO0, maybe there's something that isn't properly changed in PSX mode init? [Compiling a list of PSX games that do and don't work](https://forums.pcsx2.net/Thread-PSX-Memory-Card-Compatibility). Notable, Final Fantasy 8 is spewing out console messages about an SIO data value that it does not have a routine to handle.

### Update: The FF 8 Pocketstation problem
FF 8 is, in the presence of a PS2 card, spewing out 0x58 as an unhandled data value. This value is now known to be associated with Pocketstation. The PS2 memcard write fuction doesn't have any support for this at all; the memcard write PSX function, in contrast, does (although it just discards the call). Even more noteworthy, when no PS2 card is inserted and Pocketstation calls are made to execute the normal PSX payload, FF 8 sees the card flawlessly, but the entire system as a result sees a Pocketstation, rather than a PSX card. **_BUT_**, if a PS2 card is in slot 1, it appears the PS2 memcard write function is firing, with the Pocketstation hex, which is unhandled, and **_COMPLETELY_** ignoring the memcard write PSX function. **_BUT THEN_**, if the PS2 card is in slot 2, and the PSX card is in slot 1, it _works_. It still dumps the warning for unhandled Pocketstation calls, but it still _works_. So I infer, the SIO mode needs to be based on the _emulator's running state_, not the card type. Realistically a PSX game should not even have access to a PS2 card, so there shouldn't be any prospect of firing a PS2 memcard function while PSX mode is active. As an added bonus if things still don't work, we can look into Pocketstation calls deeper; we might be able to fool it by doctoring the data value, probably just a decrement to 0x57.

### Update 2: The FF 8 problem DNE on PSX
I've been informed that FF 8 works flawlessly on proper PSX emulators such as PCSXR, which doesn't have any handlers for Pocketstation (that I've seen). So either the PS2's PSX mode is causing a fundamental change in the SIO data values, or we just need to look at PCSXR for how it handles SIO data values.

## DMA 3 x 10^99
DMA 3 is the DMA channel for disc access, and this has a field day on FMVs. Lots of `DMA 3 NOT READY`. Audio either doesn't load or the next chunk plays before the last finished. Visuals are sped up and only part of a frame is loaded. This suggests a clock may be running too fast.

## PGIF FIFO is a waterfall
Digimon World 3: Running the EE in interpreter mode with EE cache enabled not only absolutely breaks things, but we get this waterfalling through console: `PGIF FIFO overflow! sz= 8`. The unpredictability of how it does is mildly impressive. In Digimon World 3, three different behaviors have been noted:
1. The game completely freezes, but the last audio voice continues to play, slowly fading out after a few seconds. Letting the game sit and age much longer without rebooting or loading a save state back into memory risks crashing the entire emulator.
2. The game can proceed normally, but the EE interpreter and EE cache together prove that absolute zero is not just a theory and that particles and matter can in fact have zero energy and cease movement altogether. 
3. A behavior similar to selecting no renderer in GS; the current frame freezes on screen but audio continues to play, and disabling the frame limiter gives an extreme speed boost. However, controller input is also either lost, or the sounds from on screen cursors moving are not playing. There's no way to tell without seeing screen output.

## Why is VIF having a field day
VIF is another subsystem gone rogue. The exact problem is unknown but VIF seems active when FMV playback is running. I suspect it _could_ be related to the DMA 3 problem, but there's no proof to indicate this as a fact. Some console output courtesy of CK1:

`eReg(00206750 a95fa88f): HwRead32     @ 0x10003C00/VIF1_STAT        -> 0x00000041`

`eReg(00206790 a95fa89c): HwWrite128   @ 0x10005000/VIF1_FIFO        <- 0x8325A0C9.5472005A.00557300.71005774`

`VIF (00206790 a95fa89c): WriteFIFO/VIF1 <- 0x8325A0C9.5472005A.00557300.71005774`

`eReg(00206790 a95fa89c): HwWrite128   @ 0x10005000/VIF1_FIFO        <- 0x57720054.00`

## GS HW, perhaps within the next decade or so?
Less dreams, more memes. Perhaps we'll get adventurous enough for this one at some point. Various types of corruption ranging from scrambled textures, abhorrent upscale lines, and flickering problems. Apparently even the SW renderers have problems, so this probably isn't happening any time soon...