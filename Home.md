Welcome to the psychic-probe wiki!


### Isolation

Many industrial high-bandwidth isolation systems use fiber optic cables. TOSLINK-like components are pretty cheap: ‎‎EAPLTAA4‎ TX + PLR135/T10‎ RX + 6m TOSLINK cable = <20. Advantages:

 * Noise can't couple into the output.
 * The comms lines can't inadvertently become live.

This is a bit more complexity than I want, though - and I'll need to build a separate RX module for each probe.

A simple optocoupler and some shielded wire seems like a better option.

### Local storage

EEPROMs seem to max out at <2Mb - less than a second of capture at 1Mbps with a 12 bit ADC.

