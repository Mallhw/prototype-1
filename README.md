# Prototype 1

The first crude MobyGlobal prototype: one hydrophone, one small computer, one battery, in a box that floats.

The goal is to answer three questions as cheaply as possible:

1. Does the hydrophone give us clean audio in the 50-500 Hz band?
2. Does our whale-call model run in real time on the UNO Q from that audio?
3. Does the whole thing survive a few hours in the water on battery?

It is not a product. No solar, no cellular, no GPS, no printed hull. Those come after these three answers.

## How it fits together

```mermaid
flowchart LR
    H[H2d hydrophone<br/>in the water] -->|3.5 mm TRS, 9 m cable| A[TRS to USB-C<br/>audio adapter]
    A -->|USB-C| HUB[USB-C hub with<br/>power passthrough]
    PB[USB-C power bank] -->|power| HUB
    HUB -->|USB-C, power + data| Q[Arduino UNO Q<br/>runs the model]
    Q -->|Wi-Fi| L[Laptop on the dock<br/>shows detections]
```

Everything right of the hydrophone cable, except the laptop, sits inside the dry box.

## Two stages

**Stage 0: laptop on the dock (about $291).** Hydrophone, adapter, laptop, and a tub for the first wet test. No box, no battery. This proves the sensor and the model work together before anything else is bought.

**Stage 1: floating box (about $104 more).** Swap the laptop for the UNO Q, add the hub, power bank and dry box. This is the crude buoy.

Do Stage 0 first. If the audio is bad, nothing in Stage 1 fixes it.

## Parts

Only the two Aquarian prices come from the seller's site. Every other price is an estimate. `bom.csv` has the same list for ordering.

### Stage 0

| # | Part | Qty | Price | Have it? |
|---|---|---|---|---|
| 1 | Aquarian Audio H2d hydrophone, **3.5 mm TRS**, 9 m cable | 1 | $256 (seen for the XLR 9 m version; confirm the 3.5 mm price) | No |
| 2 | Aquarian 3.5 mm TRS powered mic input to USB-C adapter | 1 | $24.99 | No |
| 3 | Laptop | 1 | $0 | Yes |
| 4 | Bucket or storage tub, 20 L or larger | 1 | ~$10 | ? |

### Stage 1

| # | Part | Qty | Price | Have it? |
|---|---|---|---|---|
| 5 | Arduino UNO Q 4GB (ABX00173) | 1 | $0 | Yes |
| 6 | USB-C hub with power-delivery passthrough | 1 | ~$20 | No |
| 7 | USB-C PD power bank, 10,000 mAh or larger | 1 | ~$25 | ? |
| 8 | Short USB-C to USB-C cables, 15-30 cm | 2 | ~$5 each | ? |
| 9 | Waterproof dry box, about 20 x 15 x 10 cm inside | 1 | ~$15 | No |
| 10 | Cable gland sized to the H2d cable | 1 | ~$8 | No |
| 11 | Marine sealant or silicone | 1 | ~$8 | ? |
| 12 | Desiccant packs | 5 | ~$1 each | ? |
| 13 | Foam block or pool noodle, plus 3 m of line | 1 | ~$8 | ? |
| 14 | Zip ties and a strip of bungee cord | 1 | ~$5 | ? |

**Total: about $291 for Stage 0, about $395 for both stages.**

### Why these parts

- **H2d, 3.5 mm version.** It has a built-in preamp and runs on 2-5 V plug-in power, which a small board can supply. The XLR version needs 24-48 V phantom power, which a battery box cannot easily supply.
- **The Aquarian USB-C adapter.** It provides the plug-in power and the analog-to-digital conversion in one part, so there is no circuit to build.
- **UNO Q instead of the ESP32-S3.** The model needs Python audio features plus a neural network. That runs as-is on the UNO Q's Linux side and would need a rewrite for the ESP32.
- **Hub with power passthrough.** The UNO Q has a single USB-C port. At HackMIT, USB-C peripherals stopped working when the board was powered through the VIN pin, so power goes in through the hub.
- **Dry box instead of a printed hull.** Neither existing hull fits this stack (buoy v2 is sized for an ESP32 and a 5,000 mAh bank; the SLA hull fits the UNO Q but little battery). A box is good enough to learn from.

## Build steps

### Stage 0

1. Plug the hydrophone into the adapter and the adapter into the laptop. Check that it shows up as an audio input.
2. Put the hydrophone in a tub of water. Record one minute. Tap the tub and confirm the taps are in the recording.
3. Look at a spectrogram of a quiet minute. Note any hum (50/60 Hz and multiples) and the general noise level below 500 Hz.
4. Run the live tester on the laptop with the hydrophone as the input. Use the `moby_narw` model, not `keiko` (see "Known limits").
5. Take it to a dock. Lower the hydrophone 3-5 m. Record 10 minutes of raw audio and save it.

### Stage 1

1. Bench first, no box: power bank into the hub's power port, hub into the UNO Q, adapter into the hub. Confirm the UNO Q sees the audio input.
2. Run the model on the UNO Q against the tub. Check that it keeps up with real time and note how hot the board gets.
3. Measure runtime: start with a full power bank and log how long the board stays up.
4. Measure the H2d cable diameter, then drill the box and fit the gland. Seal it. Leave a 10 cm service loop of cable inside.
5. Dunk the sealed box, empty, for 30 minutes with a paper towel inside. If the towel is dry, load the electronics and desiccant.
6. Tie the hydrophone cable to the box with a short length of bungee so box motion does not tug the hydrophone.
7. Float it off a dock on a tether for 2 hours. Watch detections on the laptop over Wi-Fi.

## What counts as passing

| Question | Pass |
|---|---|
| Clean audio? | A 10-minute dock recording with no clipping and no hum that dominates the 50-500 Hz band |
| Model runs on the board? | The UNO Q scores audio at least as fast as it arrives, for 30 minutes straight |
| Survives the water? | 2 hours afloat, box dry inside, board still running at the end |

## Known limits

- **The model has never been tested on a real hydrophone.** All results so far are on recorded clips.
- **Use `moby_narw`, not `keiko`.** The `keiko` weights score plain noise as a whale. `moby_narw` does not.
- **`moby_narw` was trained on North Atlantic right whale calls.** Off California the whales are mostly grays, humpbacks and blues. A dock test here checks the audio chain, not detection accuracy.
- **Aquarian does not publish a response curve for the H2d.** We cannot report absolute sound levels from it.

## Open questions

- Does the Aquarian USB-C adapter work on the UNO Q's Linux side without a driver? Check in Stage 1 step 1 before sealing anything.
- What is the real power draw? The runtime estimate (9-18 hours on 10,000 mAh) assumes 2-4 W and is a guess.
- What is the H2d cable diameter? It sets the gland size.

## After this

If all three pass: cellular modem and GPS, a battery monitor, solar, and a hull that fits the stack.
