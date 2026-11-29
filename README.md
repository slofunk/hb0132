# WWVB Clock on a Nano with a Built-in OLED

A tiny radio clock that sets itself from **WWVB**, the NIST time station near Fort Collins, Colorado. No internet, no GPS, no Wi-Fi: just a 60 kHz receiver, an Arduino Nano, and a little patience.

I built this while working through **HackerBox 0132: Samuel**, which includes a 60 kHz WWVB receiver module and a Nano with a 0.91" OLED glued right onto it. The instructable points to a few decoder sketches. I liked how robust jremington's was, so I wanted it running on that built-in screen.

## What it does

- Listens to the WWVB time code (1 bit per second, 60 bits per minute)
- Finds the start of each frame, decodes the time and date, and sets the Nano's clock
- Shows everything live on the OLED:

```
RX  bit23 1        <- RX while hunting, LOCK once it has the time; current bit + value (0/1/M/?)
22:15:50           <- local time, double-size
11/28/26   1/1     <- date, and good/checked frame count
```

- The D13 LED mirrors the receiver output, so you can see the pulses without a scope

## Hardware

- Arduino Nano V3 with the 0.91" 128x32 SSD1306 OLED (I2C on A4/A5), from HackerBox 0132
- 60 kHz WWVB receiver module with ferrite rod (CME6005-type; mine is marked RCC02)

| Module pin | Nano |
|------------|------|
| VDD        | 3V3 (**not** 5V) |
| GND (mine was the unlabeled pin; check with a meter) | GND |
| P / PON    | GND (keeps the receiver on) |
| T / TCON   | D7 |

## Libraries

Install both from the Arduino Library Manager:

- **U8g2** by olikraus (the sketch uses its lightweight U8x8 text mode)
- **Time** by Michael Margolis

## Settings worth knowing about

At the top of the sketch:

- `LOCALTIMEZONE` defaults to `EST`. Set your own zone; DST comes from the WWVB signal itself.
- `RADIO_INVERT`: if the D13 LED is mostly ON with short OFF blips, your receiver's output is upside down. Set this to `1`.
- If the screen stays blank, try the `WINSTAR` version of the display constructor, or copy the constructor from the HackerBox `Nano_OLED_Hello.ino` example.

## Lessons learned the hard way

- **Keep the antenna away from the Nano.** My first attempt just flickered randomly. The Nano and the OLED's charge pump are noisy right where the receiver is listening. Moving the module and rod a few inches away was the difference between garbage and a clean lock, in a basement no less.
- **Random flicker on D13 is noise, not data.** A good signal is a steady once-a-second pulse of 0.2, 0.5, or 0.8 seconds.
- **The original sketch drives the power pin HIGH**, which turns this style of module *off*. I flipped it to LOW, but just tying P to GND is simpler.
- **Power banks can shut off** at this low current draw, and their switching noise can stomp on 60 kHz. AA batteries are quieter.
- **The screen freezes while syncing.** That's normal; the sync routine waits for two marker pulses in a row.
- First lock usually takes a few minutes. Night is better.

## Credits and inspiration

This is a small remix. The hard parts were done by other people:

- **jremington / [WWVB_decoder](https://github.com/jremington/WWVB_decoder)**: the cross-correlation decoder (`WWVB_15.ino`) that this is built on
- **bhall66 / [WWVB-clock](https://github.com/bhall66/WWVB-clock)** and **ahooper / [WWVBClock](https://github.com/ahooper/WWVBClock)**: the earlier projects jremington's work builds on
- **[HackerBox 0132: Samuel](https://www.instructables.com/HackerBox-0132-Samuel/)**: the kit, the hardware, and the nudge to try it
- **NIST** for keeping WWVB on the air

Check the upstream repos for their licensing before you reuse their code.

## How the tweaks happened

I worked out the OLED display, the polarity flag, the power-pin fix, and the D13 mirror in a back-and-forth chat with Claude. It wrote the changes, and I wired it up, tested it, and chased the noise problems on the bench until it locked. The decoding itself is still jremington's.

---
