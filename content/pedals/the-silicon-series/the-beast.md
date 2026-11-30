# The Beast

**tl;dr: A ProCo Rat-style distortion with a far more flexible tone control and switchable symmetric or asymmetric clipping.**

The Rat is one of the great distortion pedals, and a lovely example of how much character can come from very few parts. There is one op amp doing the gain, a pair of diodes doing the clipping, a single knob to tame the top end and a simple buffer to drive the outside world. The Beast keeps the heart of that circuit, the heavily driven, slow op amp, and changes two things. The Rat's tone control makes way for the Valve Wizard's "Bone-Ray" tone stack, and a switch lets you choose how the signal is clipped.

*[Photo: the finished Beast]*

## The gain stage

[![Schematic: op amp gain stage](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Gain.svg)](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Gain.svg)

The gain stage is a standard non-inverting amplifier, with the Distortion pot (100k in the original) as the feedback resistor. The clever part is underneath: instead of one resistor and capacitor to ground, the Rat has two series networks in parallel.

| Network | Corner frequency | Gain it adds at maximum Distortion |
| --- | --- | --- |
| 560R and 4.7µF | about 60Hz | about 180 times |
| 47R and 2.2µF | about 1.5kHz | about 2,100 times |

Above both corners, the two resistors act in parallel (about 43R), so the theoretical gain is around 2,300 times, or 67dB. Lower notes get much less. This keeps the bass from turning to mush while the upper mids and treble are driven very hard. A 100pF capacitor across the pot rolls off the extreme top, starting at about 16kHz with the pot at maximum and higher as you turn it down.

## Why a slow op amp?

The original op amp is the LM308, which by modern standards is not very good. In particular, its slew rate (how fast the output can move) is only about 0.3V/µs with the usual 30pF compensation capacitor, compared with 13V/µs for a TL071. The fastest full-size sine wave an op amp can reproduce is set by:

$$f_{max} = \frac{SR}{2 \pi V_{peak}}$$

With an output swing of around 3.5V peak from a 9V supply, that is under 14kHz for the LM308, against several hundred kilohertz for the TL071. With a clipped signal, which wants to jump from one extreme to the other, the effect is to slope off the edges. The op amp also runs short of gain at high frequencies, so you never really get all of that 67dB. Together these soften the fizz and give the Rat much of its thick, slightly spongy feel.

The LM308 is obsolete, although it is possible to track down used and New Old Stock (NOS) parts online. However, the best device to use is now the OP07 – a current part that requires no external compensation, has a reliable Slew Rate of 0.3V/µs, and is available in both DIP and SMT form. The PCB comes in two versions – one with a DIP socket fitted for the op amp with a linkable compensation capacitor, and one with a SMT OP07 fitted. If you’re set on using a NOS part or another amplifier altogether, then you can choose the “Custom Shop” version. Otherwise, just stick with the stock OP07. NB: On the custom shop, only fit the compensation link for amplifiers that need it – e.g. don’t fit it for a DIP OP07.

## Clipping

[![Schematic: clipping, tone stack and output](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Tone-1.svg)](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Tone-1.svg)

After the op amp in the original Rat, the signal passes through a coupling capacitor and a 1k resistor to a pair of back-to-back silicon diodes to ground (1N914 or 1N4148). Once the signal exceeds a diode’s forward voltage, roughly 0.6V, the diode conducts, and the top of the waveform is flattened. This is hard clipping, in contrast to the softer Tube Screamer arrangement with the diodes in the op amp’s feedback loop.

The Beast has two diodes in series for each half of the waveform. The Symmetry switch can short out one diode on one side, and the configuration link does the same on the other. With the link fitted, the switch selects 1+1 (symmetric) or 2+1 (asymmetric). Without it, the choice is 2+2 (symmetric) or 1+2 (asymmetric), with a higher symmetric threshold and a slightly different character.

## The Bone-Ray tone stack

The Rat's "Filter" control is a single variable low-pass filter: a 100k pot and 1.5k resistor feeding a 3.3nF capacitor. It works backwards compared with most tone controls, cutting more treble as you turn it up, from a corner of about 32kHz down to under 500Hz. It is effective, but it can only ever take top end away.

The Bone-Ray, devised by Merlin Blencowe (the Valve Wizard), is essentially the tilt control from a Big Muff with a second control for the mids.

- **Tilt** blends between a low-pass and a high-pass path, so one knob moves the balance from dark and full to bright and cutting.
- **Mid** changes the shape around the pivot point, from scooped through to humped.

The scooped settings head towards Big Muff territory, while a mid hump helps a heavily distorted sound cut through a band mix. Like any passive tone stack, it loses some signal and is sensitive to what it drives, so it needs to be followed by a high-impedance stage. The Tonestack plots for the Tilt and Mid controls are below:

[![Tone stack response: Tilt](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Tilt-small.png)](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Tilt.png)

[![Tone stack response: Mid](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Mid-small.png)](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/Mid.png)

## Output and power

The original Rat follows its filter with a JFET source follower and a 100k Volume pot. It runs from 9V, with a pair of resistors creating a 4.5V reference for the op amp. Because of the more complex tone controls, with their attendant losses, the Beast follows the Volume control with an op amp buffer with some make-up gain (a factor of 3.4).

The PSU, below, uses the standard polarity protection and LC filtering found on most Perspective pedals, and the second half of the TL072 is used to provide the virtual ground.

[![Schematic: power supply and virtual ground](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/PSU-1.svg)](https://perspectiveamplification.co.uk/wp-content/uploads/2026/11/PSU-1.svg)

*[Check: bypass switching and current draw, if they are to be covered]*

## Controls

| Control | What it does |
| --- | --- |
| Distortion | Sets the gain of the op amp stage |
| Tilt | Moves the tonal balance between bass and treble |
| Mid | Scoops or boosts the middle |
| Volume | Sets the output volume |
| Symmetry | Selects symmetric or asymmetric clipping |

## Sources

*[Check: this section is not yet on the live page]*

- [ElectroSmash: ProCo Rat analysis](https://electrosmash.com/proco-rat), for the original circuit values
- [The Amp Garage discussion of the Bone-Ray](https://ampgarage.com/forum/viewtopic.php?t=18392) *[Check: page did not load when tested on 2026-11-30]*
- Merlin Blencowe, Designing Valve Preamps for Guitar and Bass *[Check: that it covers the Bone-Ray]*
