# silicio

**english** · [español](README.es.md)

hi, i'm francisco, from chile. silicio is a circuit simulator i've been building since october where everything is made of transistors, and you can zoom into any chip until you see them switching. kind of like zooming into google earth, but inside a cpu. that was the whole idea from day one.

[![condor, an 8-bit computer made of 6,609 transistors](capturas/condor.jpg)](https://github.com/franciscoaldun/silicio/releases/download/v1.0.1/Silicio-video-condor.mp4)

[watch the video (64 s)](https://github.com/franciscoaldun/silicio/releases/download/v1.0.1/Silicio-video-condor.mp4) · [free version](https://github.com/franciscoaldun/silicio/releases/download/v1.2.0/Silicio-1.2.0-gratis-portable.zip) · [silicio premium](#premium)

## what it does

the part i'm proudest of is condor, an 8-bit computer made of 6,609 transistors, connected with real wires, running fibonacci. you can zoom from the board into the cpu, then into the gates, then into the transistors, and it keeps running at every level while you look at it. there's also a microscope view that shows each chip like real silicon, with the metal layers lighting up, and a button that builds the chip layer by layer like in a fab.

![zooming into the frequency divider](capturas/zoom-infinito.jpg)

it also works as a normal breadboard. you put real parts (74HC chips, the 555, op amps, lcd and oled displays, sensors, servos, 39 chips in total) and they behave like the real ones: an led without a resistor burns, a floating cmos input reads garbage, a chip without gnd just doesn't work. when your circuit works you can export it to kicad and make an actual pcb.

![breadboard with a 74HC00](capturas/protoboard-74hc00.jpg)

there's an esp32-c3 and an arduino uno that run real code. you write c, press F9 and it compiles and runs inside the simulated chip, with a serial monitor. the displays and sensors get the real protocol bit by bit, so if your i2c is wrong, it's wrong here too.

![esp32-c3 with displays](capturas/esp32-pantallas.jpg)

there's also a small lab to measure everything: oscilloscope (4 channels, fft), multimeter, logic analyzer that decodes i2c, spi and uart, a function generator and a bench power supply with current limit.

![generator, oscilloscope and multimeter](capturas/instrumentos.jpg)

every chip has its datasheet inside the program, no internet needed, and you can write verilog and watch it turn into gates and transistors.

version 1.1 is mostly about making real things. the pcb editor now does what the paid programs do: parts on both sides, copper zones, blind and buried vias, teardrops, net classes with voltage and current, live rule checks, panels, gold fingers, a 3d view and the files to order the board at jlcpcb. this one is an esp32-p4 board, 6 layers, routed from scratch inside silicio:

![esp32-p4 board in 3d](capturas/placa-3d.jpg)

![the pcb editor with the esp32-p4 board](capturas/placa-editor.jpg)

you can also put a bare chip on the board with gold wires, send your chip to space and see how often radiation would break it, and use the same free tools the foundries use (icarus, verilator, gtkwave, ngspice, klayout, freerouting and librelane). and there's picaflor, a 4-bit computer made of 386 loose transistors, no chips at all. press STEP and it adds 1, 3, 6, 10.

![picaflor, a computer made of 386 transistors](capturas/picaflor.jpg)

version 1.2 is about making it fast on any computer. the realistic photos of the parts used to take every core of your cpu for a while each time you opened a breadboard; now the examples come with them already made, and anything heavy uses at most half of your cores in windows' power saving mode. when nothing is moving silicio stops redrawing, so an idle window barely uses your cpu and your laptop battery lasts longer. boards also look like a person designed them: leds and resistors that are in a row on your breadboard stay in a row on the pcb, parts face the same way, 4 mounting holes or none, and making the factory files is 2.6 times faster.

![a 10 led sequencer with a 555 and a 74HC4017, laid out by silicio](capturas/placa-leds.jpg)

## try it

download [Silicio-1.2.0-gratis-portable.zip](https://github.com/franciscoaldun/silicio/releases/download/v1.2.0/Silicio-1.2.0-gratis-portable.zip), unzip it and open `silicio.exe`. the free version has everything, it just can't save or export, so when you close it your circuit is gone. windows 10/11 64-bit, any cpu (celeron too), works offline, english and spanish. windows will probably say "windows protected your pc" because the program is new: "more info" → "run anyway".

## premium

silicio premium is the same program, but it saves and exports: your projects, kicad boards, gerbers, the files for the factory and your chips for the foundry. buying it is what lets me keep working on this full time.

- [microsoft store](https://apps.microsoft.com/detail/9PFK8C3LC5NB): silicio premium installs from the store and updates itself. if you bought silicio there before, you already have it.
- itch.io (soon): you pay and download silicio premium with your key.

premium is a separate download: the free version doesn't even have the code that saves, so there's nothing in it to unlock. your settings stay the same when you switch.

## schools

if you teach electronics, digital systems or computer architecture and want it for a computer lab, write me at contacto@franciscoaldunate.cl. there's a license for schools and companies.

## other stuff

- it's not open source, all rights reserved ([license](LICENCIA.md), in spanish). what you build with it is yours.
- it doesn't collect any data, and it only goes online if you ask it to ([privacy](PRIVACIDAD.md)).
- third party stuff in [TERCEROS.md](TERCEROS.md), changes in [CAMBIOS.md](CAMBIOS.md) (spanish for now).
- dated record of each version on zenodo: [1.0.1](https://doi.org/10.5281/zenodo.24134452) and [0.6.1](https://doi.org/10.5281/zenodo.23460025). the sha-256 of every file is in the [releases](https://github.com/franciscoaldun/silicio/releases).

bugs, ideas, anything: open an issue or write me, i read everything.

francisco
