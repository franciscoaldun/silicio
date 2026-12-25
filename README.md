# silicio

**english** · [español](README.es.md)

hi, i'm francisco, from chile. silicio is a windows program where you say what you want to invent and it designs the chip and the board with you, then shows it assembled and running. you can zoom in until you see every transistor switching, kind of like google earth but inside a chip. that was the whole idea from day one.

[![kronos, a clock that sets itself from the gps satellites, with its own 15,096-transistor chip](capturas/kronos.jpg)](https://silicio.app/en)

[silicio.app](https://silicio.app/en) · [download it for free](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-instalar.exe) · [silicio premium](#premium)

## what's new in 2.0

the clock up there is kronos. it takes the time from the gps satellites and it has its own chip, with 15,096 transistors. the first version came out of five messages and seven minutes of ai, and [the log is on the website](https://silicio.app/en#registro), with the hour of each thing.

![from the board to one transistor](capturas/acercamiento.jpg)

you type an idea in your own words. silicio asks what's missing, with buttons, designs the chip, draws the silicon layer by layer, routes the board and switches it on in 3d. you can press its buttons, heat it up, hide the satellites or turn the room light off. it works with claude, chatgpt, gemini, nvidia's free models or one running on your computer, always with your own account.

before you order anything, silicio, ngspice and kicad (free, if you have it) each check the design, and it warns you about things that work on screen and burn on a real board. nobody has manufactured the example boards yet, so order a test one first.

## what it does

there's a lot more in it. the part i'm proudest of is condor, an 8-bit computer made of 6,609 transistors, connected with real wires, running fibonacci. you can zoom from the board into the cpu, then into the gates, then into the transistors, and it keeps running at every level while you look at it. there's also a microscope view that shows each chip like real silicon, with the metal layers lighting up, and a button that builds the chip layer by layer like in a fab.

![zooming into the frequency divider](capturas/zoom-infinito.jpg)

it also works as a normal breadboard. you put real parts (74HC chips, the 555, op amps, lcd and oled displays, sensors, servos, 41 chips in total) and they behave like the real ones: an led without a resistor burns, a floating cmos input reads garbage, a chip without gnd just doesn't work. when your circuit works you can export it to kicad and make an actual pcb.

![breadboard with a 74HC00](capturas/protoboard-74hc00.jpg)

there's an esp32-c3 and an arduino uno that run real code. you write c, press F9 and it compiles and runs inside the simulated chip, with a serial monitor. the displays and sensors get the real protocol bit by bit, so if your i2c is wrong, it's wrong here too.

![esp32-c3 with displays](capturas/esp32-pantallas.jpg)

there's also a small lab to measure everything: oscilloscope (4 channels, fft), multimeter, logic analyzer that decodes i2c, spi and uart, a function generator and a bench power supply with current limit.

![generator, oscilloscope and multimeter](capturas/instrumentos.jpg)

every chip has its datasheet inside the program, no internet needed, and you can write verilog and watch it turn into gates and transistors.

the pcb editor does what the paid programs do: parts on both sides, copper zones, blind and buried vias, teardrops, net classes with voltage and current, live rule checks, panels, gold fingers, a 3d view and the files to order the board at jlcpcb. this one is an esp32-p4 board, 6 layers, routed from scratch inside silicio:

![esp32-p4 board in 3d](capturas/placa-3d.jpg)

![the pcb editor with the esp32-p4 board](capturas/placa-editor.jpg)

you can also put a bare chip on the board with gold wires, send your chip to space and see how often radiation would break it, and use the same free tools the foundries use (icarus, verilator, gtkwave, ngspice, klayout, freerouting and librelane). and there's picaflor, a 4-bit computer made of 386 loose transistors, no chips at all. press STEP and it adds 1, 3, 6, 10.

![picaflor, a computer made of 386 transistors](capturas/picaflor.jpg)

it's fast on any computer, laptops without a graphics card too. boards look like a person designed them: leds and resistors that are in a row on your breadboard stay in a row on the pcb, and parts face the same way.

![a 10 led sequencer with a 555 and a 74HC4017, laid out by silicio](capturas/placa-leds.jpg)

## examples

it comes with 46 projects that open already running: from an led with a button to an 8-bit computer and a clock that sets itself from the satellites. what each one does, its parts and its code are in [EXAMPLES.md](EXAMPLES.md), and with bigger pictures on [silicio.app](https://silicio.app/en/examples).

## try it

download [Silicio-2.0.0-instalar.exe](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-instalar.exe) (77 mb), or the [portable zip](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-gratis-portable.zip) if you don't want to install anything. the free version has everything, it just can't save, export or make the factory files. windows 10/11 64-bit, any cpu (celeron too), english and spanish. it works offline, except for the ai. windows will probably say "windows protected your pc" because the program is new: "more info" → "run anyway".

## premium

silicio premium is the same program, but it saves and exports: your projects, kicad boards, gerbers, the files for the factory and your chips for the foundry. buying it is what lets me keep working on this full time.

- [silicio.app](https://silicio.app/en/buy): us$24.99, one payment, yours forever on up to 3 computers. you get your key right there and activate it with one button. 14 days to return it.
- [microsoft store](https://apps.microsoft.com/detail/9PFK8C3LC5NB): installs from the store and updates itself. if you bought silicio there before, you already have it, and 2.0 will arrive as an update.

the free version doesn't even have the code that saves, so there's nothing in it to unlock. your settings stay the same when you switch.

## schools

if you teach electronics, digital systems or computer architecture and want it for a computer lab, write me at contacto@franciscoaldunate.cl. there's a license for schools and companies.

## other stuff

- it's not open source, all rights reserved ([license](LICENCIA.md), in spanish). what you build with it is yours.
- it doesn't collect your data. what goes online and why is in [privacy](PRIVACIDAD.md).
- third party stuff in [TERCEROS.md](TERCEROS.md), changes in [CAMBIOS.md](CAMBIOS.md) (spanish for now).
- dated records on zenodo: [2.0](https://doi.org/10.5281/zenodo.25618098), [1.0.1](https://doi.org/10.5281/zenodo.24134452) and [0.6.1](https://doi.org/10.5281/zenodo.23460025). the sha-256 of every file is in the [releases](https://github.com/franciscoaldun/silicio/releases).

bugs, ideas, anything: open an issue or write me, i read everything.

francisco
