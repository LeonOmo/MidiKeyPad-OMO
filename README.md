# MidiKeyPad-OMO

## What is this project?

The MidiKeypad is circuit board built around the ESP32-S3-Zero created to serve as a  pocket sized MIDI input device for sound generation.

## What does it do?

The Midi Keypad OMO is a version of Kais Midi Keypad but with a few changes. Build around the Waveshare ESP32-S3-Zero

- Microcontroller: Waveshare ESP32-S3-Zero
- Switches: For instrument choice (preset change)
- Rotary Encoder: Tempo adjustments
- Slide Potentiometers: For volume controller
- Midi Controlls: Exposed copper for note input (7 Playable Notes)

## Why does it exist?

- Just for the love of the game?: My intentions behind making this was for the pure joy i get from designing / soldering / wiring 

## Bill of Materials

| Designator | Component | LCSC Number / Link | Amount | Total Price | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| U1 | ESP32-S3-Zero | https://www.aliexpress.com/ssr/300000512/BundleDealsDutyCovered | 1x | 5,17 € / 5,79 $ | The Brain |
| RV1-2 | Potentiometer Bourns PTA1543 Single Slide | https://de.aliexpress.com/item/1005007386348713.html| 2x | 6,10 € / 6,83 $ | Sliding Potentiometer for volume control |
| SW1-3 | Kailh Choc Low Profile Switch | https://de.aliexpress.com/item/1005011812200097.html | 3x | 7,61 € / 8,52 $ | For switching between presets / instruments |
| SW4 | EC11 Rotary Encoder | https://de.aliexpress.com/item/1005008716778661.html | 1x | 2,69 € / 3,01 $ | Used to control and adjust the tempo |
| PCB | PCB | [JLCPCB](https://jlcpcb.com/) | 1x | 4,00 $ | The PCB |
| Total Price | | 28,15 $ | | | |
| Shipping | | JLPCB 6,04 $ | | | |
| Total price with shipping | 34,19 $ | | | | |

## Tools

- PCB Design: KiCAD
- Case Design: Onshape
- Firmware: Arduino IDE (C++) (Very likely)

## Schematic

The Schematics in KiCAD

<img width="764" height="611" alt="image" src="https://github.com/user-attachments/assets/4dc442dd-fbf2-40cc-b34f-6005cea661bb" />

## PCB

The PCB in KiCAD

<img width="725" height="563" alt="image" src="https://github.com/user-attachments/assets/e97aa892-c843-4701-835e-c88515149dc1" />
<img width="406" height="375" alt="Screenshot 2026-10-20 174000" src="https://github.com/user-attachments/assets/51a8be72-8ebf-4bdc-8968-6379e4fe2bd7" />

## Case

https://cad.onshape.com/documents/094968fce34e9aab5a1f2393/w/caf22d6de47d36be16e959e0/e/c05290b9d0ff3e74667c5e7b

<img width="581" height="485" alt="Screenshot 2026-12-14 191238" src="https://github.com/user-attachments/assets/c8a42298-6620-4bdf-9557-fada8a213bf1" />
<img width="731" height="593" alt="Screenshot 2026-12-14 191229" src="https://github.com/user-attachments/assets/f6fb7e23-2ba7-4a9b-8a21-c6b250c1e077" />


## Extra

Yes i know i should be more creative with projects like these but Kais version is just so amazing that i wanted to make a similar one. At this project, Im most proud of my PCB wiring as it is way cleaner than my lasts and you can just see where what is going where. 

## Bonus

Before i saw the Midi Keypad i wanted to make "MusicMaker!" which is probably a future project of mine. The MusicMaker! will be sort of the same but i will use a buzzer / noise output to make noise and also it will have batteries.

<img width="941" height="584" alt="image" src="https://github.com/user-attachments/assets/41da697e-cd06-4ea1-8e5d-e4d483fe5c1f" />
