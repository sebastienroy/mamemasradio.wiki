# Architecture design
## Hardware
* Raspberry Pi Zero W
* Soundcard :  Hifiberry Miniamp (standalone radio), or Hifiberry DAC+ Zero (audio source for external hifi amplifier)
* Loud speakers (standalone radio)
* Man-Machine interface elements : LCD display, rotary encoder, power button
* Interface pcb and accessories pcb : a way to make electrical links from the Raspberry GPIO ports and the interface elements. To be manufactured by a dedicated factory (links provided)
* Casing.
## Software
* Radio stream player (Music Player Daemon)
* User interactions managed by python software components (specific developments)
* Based on Raspbian operating system
