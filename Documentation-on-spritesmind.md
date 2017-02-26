This is a collection of the information provided on the spritesmind thread [An authoritative reference on the YM2612](http://gendev.spritesmind.net/forum/viewtopic.php?f=24&t=386&start=136)

All text marked as quoted can be found directly on the original thread. However, the thread is very long and it gets corrected along the way so I have filtered the information on it and selected only what was eventually confirmed.

## Timers

> Comparing those simplified formulae to the ones in the YM2608 manual, Sega have either calculated these assuming a clock speed of 4MHz, or the dividers for the timers are different. It's quite possible the YM2612 has timers which have half the rate (144 clock pulses for Timer A, 144*16=2304 clock pulses for Timer B), and they've calculated for 8MHz. Can anyone confirm this?

Yes, I found that using the YM2608 documentation formulae gave timers twice as fast.

## PSG
> All 4 PSG channels at max combined is equivalent to the maximum output of a single YM2612 channel at max. 

## Related parts

> YM2413 is a OPLL, cut-down and very limited version of OPL1. It's different family, so of course information about this chip can't be used for YM2612. 

> YM2149 is a slightly enhanced clone of AY-3-8910, it's not FM synth. It's quite simple and very well documented PSG chip. YM2203 has it as addition to FM part. 

> FM part of OPN family chips is compatible in general (at least between YM2203, YM2610, YM2612), so documentation for any of chips of this family can be useful.