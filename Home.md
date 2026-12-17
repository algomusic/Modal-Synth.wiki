# Modal Synth User Guide

Modal Synth makes percussion sounds by exciting up to six resonances, called **modes**, per note. It has seven touch pads, many resonator templates, and four shared voices. The templates cover sounds such as bells, bars, bowls, drums and tines.

## Getting started

1. Connect the stereo audio output and start with a low listening level on your mixer, interface or speakers.
2. Power on with your fingers off the pads so they can calibrate. The synth starts on **VIBES**.
3. Tap the pads to play C, D, E, F, G, A and B. Pad 1 starts at MIDI note 60. Turn the encoder on the Sound page to try other templates.

| Encoder action | Function |
| --- | --- |
| Turn | Choose a template on Sound or FX ENV, choose a row on MODES, or browse Presets. |
| Click | Cycle **Sound → FX ENV → MODES**, or open and confirm a preset menu. |
| Double-click | Stop voices with a short fade. Effects tails continue. |
| Hold for about one second | Open Presets or return to the previous page. |

The dials use **pickup**. After switching pages, recalling a sound or receiving a MIDI control change, turn the dial through its current setting to take control. Sound, mode, envelope and volume changes apply to new hits. Delay and reverb adjust as you turn their dials.

The bottom-left meters on **Sound**, **FX ENV** and **MODES** show one bar per configured voice. The **V** bar on Sound and MODES shows the master volume setting for new hits.

## Sound

| Dial | Control | What it does |
| --- | --- | --- |
| 1 | **PIT** | Moves pad 1 across MIDI notes 36–84 and transposes MIDI on channel 1. Fixed-frequency modes keep their pitch. |
| 2 | **MLT** | Shapes the strike and noise. Left softens the high end, centre is neutral, and right cuts low frequencies. |
| 3 | **NSE** | Crossfades from a short strike to sustained noise. Hold the pad or key to keep the noise exciting the body. |
| 4 | **BRT** | Fades higher modes out to the left. Centre gives the template balance, and turning right boosts the higher modes. |
| 5 | **DEC** | Scales how long all modes ring, including modes you edited. |
| 6 | **DMP** | Shortens the ring of all modes, with more damping on higher modes. |
| 7 | **Volume** | Sets master volume for new hits. |

Selecting another template recalls its mode settings, Brightness, Decay, Dampen and strike position. Mallet, Noise and the FX ENV settings carry across templates.

## FX ENV

| Dial | Control | Range or action |
| --- | --- | --- |
| 1 | **TIM** | Ping-pong delay time, 31 ms to 4.5 s with PSRAM, or up to 0.5 s without it. |
| 2 | **DLY** | Delay level and repeat feedback. |
| 3 | **REV** | Stereo reverb level. |
| 4 | **A** | Envelope attack, 0–10 s. |
| 5 | **D** | Envelope decay, 0–12 s. This shapes note loudness after the attack. |
| 6 | **S** | Sustain, 0–100%. A quarter turn gives 50% sustain. |
| 7 | **R** | Envelope release, 1 ms–120 s, with finer adjustment for short releases. |

At startup, delay time is 300 ms, delay level is zero and reverb is 10%. The envelope starts with immediate attack, zero decay, full sustain and a 10-second release. Letting go stops the sustained excitation and starts the release. The resonator can fade sooner if its own decay is short.

## MODES

Turn the encoder clockwise to cycle **FREQ → DECAY → GAIN**. The selected label is shown in inverse text. Dials **1–6** edit the corresponding modes in that row. Dial **7** controls master volume. The six bars show the row’s values, and the number below each label shows the last mode edited in that row, starting with mode 1.

- **FREQ** shows a ratio of the played note, or hertz for fixed-frequency modes. The dial snaps to whole-number ratios, with fractional settings where resolution allows.
- **GAIN** shows the level a new hit will use after Brightness and strike position, at neutral MIDI velocity modulation.
- **DECAY** shows the time to fade by 60 dB, in seconds, including Dampen. The per-mode dial reaches 10 seconds at the template’s default Sound-page Decay. Global Decay scales that time. Fixed-frequency modes use pad 1 as the pitch reference for the damping readout.

Mode edits adjust the effective values while storing the underlying settings in the preset. To use an empty mode slot, give it a frequency, gain and decay.

## Presets

Hold the encoder to open Presets. The left column contains **six Factory slots** and four channel slots under **CH 2-5**. The right column contains **eleven User slots**.

- **Load** opens the selected patch on the panel for playing or editing. It briefly fades the output, stops current voices and clears delay and reverb tails.
- **Save** writes the current panel sound into a User or channel slot. Select the slot, click, choose **SAVE** and click again. The synth names the patch and reports **SAVED**. Factory slots offer **LOAD** and **EXIT**.
- Saving into a channel slot changes that channel’s sound for subsequent notes. User and channel slots are stored in flash. The panel still starts on VIBES.

Presets store the template, mode edits, sound controls, envelope, FX settings and MIDI velocity response. Master volume and channel trims are separate. For firmware editing, a User save prints a compact factory-preset row at 115200 baud. Paste the complete row into one of the six slots in `Percussion_Synth/FactoryPresets.h`.

## MIDI

| Channel | Sound |
| --- | --- |
| 1 | Current panel sound. Receives MIDI controls. |
| 2 | First channel slot. Defaults to VIBES. |
| 3 | Second channel slot. Defaults to WOOD. |
| 4 | Third channel slot. Defaults to MARIMBA. |
| 5 | Fourth channel slot. Defaults to TOM. |

Channels 2–5 use their saved pitch, exciter, mode settings and output envelope. All MIDI channels and pads share master volume, stereo effects and the same four voices. A note-off releases the matching channel and key. When the voices are busy, a new note may replace an older one.

On **Presets**, dials **1–4** trim the incoming levels on channels **2–5**, respectively, from mute to full. These trims apply to new hits, carry across preset changes and reset to full at startup. Dial **7** controls master volume.

### MIDI controls on channel 1

| CC | Function |
| --- | --- |
| 1 | Strike position. Wheel down gives the template’s normal position. |
| 7 or 14 | Master volume. |
| 8–13 | Pitch, Mallet, Noise, Brightness, Decay and Dampen, in dial order. |
| 15 | Template selection. Values 0–127 span the full list. |
| 120 or 123 | Stop all voices. |

MIDI velocity shapes loudness and brightness. At the startup Pitch setting, incoming notes play an octave higher.

## Try these sounds

- **Soft mallet:** Choose VIBES or HARP, soften Mallet and lower Brightness slightly.
- **Dry percussion:** Choose WOOD, shorten Decay and raise Dampen.
- **Sustained metal:** Choose GONG, turn Noise right and hold a pad or key.

## Troubleshooting

- **A dial seems unresponsive.** Move it through its pickup point, then play a new note.
- **A MIDI channel is silent.** Check the input channel, its saved sound and its trim on Presets. Check master volume as well.
- **Notes cut off in a busy pattern.** Ringing tails use voices. Try shorter Decay or Release, or fewer overlapping hits.
