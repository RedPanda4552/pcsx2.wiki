# The things to look into
* [SPU Sample Rate](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#spu-sample-rate)
* [Forcing 4:3 would be a nice QoL improvement](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#forcing-43-would-be-a-nice-qol-improvement)
* [Literally unbreak SIO](https://github.com/RedPanda4552/pcsx2/wiki/The-PSX-Mode-Chronicles#literally-unbreak-sio)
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

## DMA 3 x 10^99
DMA 3 is the DMA channel for disc access, and this has a field day on FMVs. Lots of `DMA 3 NOT READY`. **_Lots_**. Suspected to be an issue with timings. Audio either doesn't load or the next chunk plays before the last finished. Visuals are sped up and only part of a frame is loaded. This suggests a clock may be running too fast.

## PGIF FIFO is a waterfall
Running the EE in interpreter mode with EE cache enabled not only absolutely breaks things, but we get this waterfalling through console: `PGIF FIFO overflow! sz= 8`

## Why is VIF having a field day
VIF is another subsystem gone rogue. The exact problem is unknown but VIF seems active when FMV playback is running. Some console output courtesy of CK1:

`eReg(00206750 a95fa88f): HwRead32     @ 0x10003C00/VIF1_STAT        -> 0x00000041`

`eReg(00206790 a95fa89c): HwWrite128   @ 0x10005000/VIF1_FIFO        <- 0x8325A0C9.5472005A.00557300.71005774`

`VIF (00206790 a95fa89c): WriteFIFO/VIF1 <- 0x8325A0C9.5472005A.00557300.71005774`

`eReg(00206790 a95fa89c): HwWrite128   @ 0x10005000/VIF1_FIFO        <- 0x57720054.00`

## GS HW, perhaps within the next decade or so?
Less dreams, more memes. Perhaps we'll get adventurous enough for this one at some point.