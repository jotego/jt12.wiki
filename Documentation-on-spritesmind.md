This is a collection of the information provided on the spritesmind thread [An authoritative reference on the YM2612](http://gendev.spritesmind.net/forum/viewtopic.php?f=24&t=386&start=136)

All text marked as quoted can be found directly on the original thread. However, the thread is very long and it gets corrected along the way so I have filtered the information on it and selected only what was eventually confirmed.

Information available on the YM2608 application notes (Japanese) is not repeated here.

## Multifrequency Mode

Channel 6 does not have multifrequency mode. Only channel 3 does. Japanese documentation is correct about register location for each operator, both on the register map and on the keyon register for each individual operator.

## Timers

> Comparing those simplified formulae to the ones in the YM2608 manual, Sega have either calculated these assuming a clock speed of 4MHz, or the dividers for the timers are different. It's quite possible the YM2612 has timers which have half the rate (144 clock pulses for Timer A, 144*16=2304 clock pulses for Timer B), and they've calculated for 8MHz. Can anyone confirm this?

Yes, I found that using the YM2608 documentation formulae gave timers twice as fast.

## PSG
> All 4 PSG channels at max combined is equivalent to the maximum output of a single YM2612 channel at max. 

## Related parts

> YM2413 is a OPLL, cut-down and very limited version of OPL1. It's different family, so of course information about this chip can't be used for YM2612. 

> YM2149 is a slightly enhanced clone of AY-3-8910, it's not FM synth. It's quite simple and very well documented PSG chip. YM2203 has it as addition to FM part. 

> FM part of OPN family chips is compatible in general (at least between YM2203, YM2610, YM2612), so documentation for any of chips of this family can be useful.

## Bugs

These are _bugs_ of the real YM2612 and should be present in JT12 as well.

* A negative value of detune (DT) combined with FNUM=0 will overflow and be hearable. [Test rom by Nemesis.](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612detune.bin)
* Block/fnum information is lathed and only applied when the rest of FNUM is set. [FNUM write order test, by Nemesis.](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612FrequencyWriteOrder.bin)

