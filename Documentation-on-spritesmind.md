This is a collection of the information provided on the spritesmind thread [An authoritative reference on the YM2612](http://gendev.spritesmind.net/forum/viewtopic.php?f=24&t=386&start=136)

All text marked as quoted can be found directly on the original thread. However, the thread is very long and it gets corrected along the way so I have filtered the information on it and selected only what was eventually confirmed.

Information available on the YM2608 application notes (Japanese) is not repeated here.

## Differences from YM2608

* The YM2608 prescaler does not exist on YM2612
* The interrupt control flags of YM2608 do not exist on YM2612

## Multifrequency Mode

Channel 6 does not have multifrequency mode. Only channel 3 does. Japanese documentation is correct about register location for each operator, both on the register map and on the keyon register for each individual operator.

## Timers

> Comparing those simplified formulae to the ones in the YM2608 manual, Sega have either calculated these assuming a clock speed of 4MHz, or the dividers for the timers are different. It's quite possible the YM2612 has timers which have half the rate (144 clock pulses for Timer A, 144*16=2304 clock pulses for Timer B), and they've calculated for 8MHz. Can anyone confirm this?

Yes, I found that using the YM2608 documentation formulae gave timers twice as fast.

> And now for the new stuff. Although not mentioned in the documentation, the reset flag directly affects interrupt generation. When a timer overflows, the YM2612 checks the current state of the timer overflow bit for that timer in the status register. The YM2612 will only generate an interrupt for that timer if the overflow bit is currently unset. If the overflow bit is unset, and the enable flag is set in the timer control register, the INT line will be asserted. The INT line will remain asserted, until the reset bit for that timer is set to 1 in the timer control register, or until the timer overflows again. If the reset bit for the timer is cleared at any time, the interrupt line will immediately be negated. If the timer overflows while INT is still asserted, that is, without reset being written to, the interrupt line will immediately be negated. From this point on, no interrupts will be generated for that timer until the reset bit is set. Once the reset bit has been set when an interrupt has been missed, the INT line will not immediately be asserted. The INT line will remain negated until the timer overflows again. 

The _overflow bit_ refers to the bits in D1,D0 of DOUT.

## CSM

CSM only works when the mode bits in $27 are set to **2'b10**.

> When CSM mode is correctly enabled, each time Timer A expires, the following two steps occur, in the specified order: 
> 1. Key-on is sent to all operators in channel 3 
> 2. Key-off is sent to all operators in channel 3 

> CSM mode is active when the channel 3 mode bits are set to "10", or in other words, when register 7 is set to 10******. CSM mode is not active when the upper bits are set to 11.

On the interaction with manual keyon.

> One subtle point about CSM mode is how it interacts with manual key on/off events triggered through register 8. CSM mode doesn't trigger a "real" key-on or key-off event. Timer A expiring will NOT key-off an operator which was manually keyed on by a write to register 8. CSM mode cannot trigger a key-on or key-off for any operator which has been manually sent a key-on event to register 8, until that operator is keyed off manually by a write to register 8. 

> In other words, CSM mode only affects operators which are currently keyed off. If you were to manually key-on all operators in channel 3, then enable CSM mode, the CSM mode would have no effect until you sent a manual key-off event. If you never send a manual key-off, CSM mode will never take effect, even when the output of the operators decay to 0.

It looks like there is a **currently keyon** register for each operator.

[ROM for CSM test, by Nemesis](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612csmmode.bin)

And the output on a real PAL MD1600 MegaDrive, [here](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612csmmode.wav).

## PSG
> All 4 PSG channels at max combined is equivalent to the maximum output of a single YM2612 channel at max. 

## Related parts

> YM2413 is a OPLL, cut-down and very limited version of OPL1. It's different family, so of course information about this chip can't be used for YM2612. 

> YM2149 is a slightly enhanced clone of AY-3-8910, it's not FM synth. It's quite simple and very well documented PSG chip. YM2203 has it as addition to FM part. 

> FM part of OPN family chips is compatible in general (at least between YM2203, YM2610, YM2612), so documentation for any of chips of this family can be useful.

## Bugs & Quirks

These are _bugs_ of the real YM2612 and should be present in JT12 as well.

* A negative value of detune (DT) combined with FNUM=0 will overflow and be hearable. [Test rom by Nemesis.](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612detune.bin)
* Block/fnum information is lathed and only applied when the rest of FNUM is set. [FNUM write order test, by Nemesis.](http://nemesis.hacking-cult.org/MegaDrive/Roms/Test/Mine/YM2612/ym2612FrequencyWriteOrder.bin)

