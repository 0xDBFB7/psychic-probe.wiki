This is a little device that tries to 

### Isolation

Many industrial high-bandwidth isolation systems use fiber optic cables. TOSLINK-like components are pretty cheap: ‎‎EAPLTAA4‎ TX + PLR135/T10‎ RX + 6m TOSLINK cable = <20. Advantages:

 * Noise can't couple into the output.
 * The comms lines can't inadvertently become live.

This is a bit more complexity than I want, though - and I'll need to build a separate RX module for each probe.

A simple optocoupler and some shielded wire seems like a better option.

### Local storage

EEPROMs seem to max out at <2Mb - less than a second of capture at 1Mbps with a 12 bit ADC. SD card storage would be cool.

This also simplifies triggering: the device itself can just constantly stream data.

### Amplifier

I want 1M impedance on all inputs for safety reasons, and a +-300v (0.14v resolution) and +-12v (0.0048v resolution)

First, a 1M/10k voltage divider.

An analog switch is used to select the channel.

Then, two op amps in parallel amplify the signal by 10 and 100 times, respectively. These two streams are then each offset by 3.3/2 before being fed into separate ADC inputs.

A window comparator could be used to determine if the signal is within the low-scale range, saving us from sampling the ADC twice - we just need to read the digital pin. This'll cause aliasing and stuff at high frequencies, but we're not that interested in signal integrity. 

