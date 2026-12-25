# silicio

[english](README.md) · **español**

hola, soy francisco, de chile. silicio es un programa para windows donde cuentas lo que quieres inventar, y diseña contigo el chip y la placa y te lo muestra armado y funcionando. te puedes acercar hasta ver conmutar cada transistor, como en google earth pero adentro de un chip. esa fue la idea desde el primer dia.

[![kronos, un reloj que se pone en hora con los satélites gps y tiene un chip propio de 15.096 transistores](capturas/kronos.jpg)](https://silicio.app)

[silicio.app](https://silicio.app) · [descárgalo gratis](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-instalar.exe) · [silicio premium](#premium)

## lo nuevo de la 2.0

el reloj de arriba es kronos. toma la hora de los satélites gps y tiene su propio chip, de 15.096 transistores. la primera versión salió con cinco mensajes y siete minutos de ia, y [el registro está en la página](https://silicio.app/#registro), con la hora de cada cosa.

![de la placa a un transistor](capturas/acercamiento.jpg)

escribes una idea con tus palabras. silicio te pregunta lo que falta, con botones, diseña el chip, dibuja el silicio capa por capa, traza la placa y la enciende en 3d. le puedes apretar los botones, subirle la temperatura, taparle los satélites o apagar la luz de la pieza. funciona con claude, chatgpt, gemini, los modelos gratis de nvidia o uno en tu computador, siempre con tu propia cuenta.

antes de que pidas nada, silicio, ngspice y kicad (es gratis, si lo tienes) revisan el diseño cada uno por su lado, y te avisa de lo que funciona en la pantalla y se quema en una placa de verdad. nadie ha fabricado todavía las placas de ejemplo, así que pide primero una de prueba.

## que hace

trae mucho más. lo que más me enorgullece es cóndor, una computadora de 8 bits hecha de 6.609 transistores, unida con cables de verdad, corriendo fibonacci. te puedes acercar desde la placa a la cpu, de la cpu a las compuertas y de ahi a los transistores, y sigue funcionando en todos los niveles mientras la miras. tambien tiene un microscopio que muestra cada chip como silicio de verdad, con las capas de metal encendiéndose, y un botón que fabrica el chip capa por capa como en una fábrica.

![zoom dentro del divisor de frecuencia](capturas/zoom-infinito.jpg)

ademas sirve como protoboard normal. pones piezas reales (chips 74HC, el 555, amplificadores, pantallas lcd y oled, sensores, servos, 41 chips en total) y se portan como las de verdad: un led sin resistencia se quema, una entrada cmos al aire lee cualquier cosa, un chip sin gnd no funciona. cuando el circuito anda lo puedes exportar a kicad y hacer la placa de verdad.

![protoboard con un 74HC00](capturas/protoboard-74hc00.jpg)

trae un esp32-c3 y un arduino uno que corren código real. escribes en c, apretas F9 y se compila y corre dentro del chip simulado, con monitor serie. las pantallas y los sensores reciben el protocolo real bit por bit, asi que si tu i2c está malo, acá también.

![esp32-c3 con pantallas](capturas/esp32-pantallas.jpg)

tambien hay un pequeño laboratorio para medir todo: osciloscopio de 4 canales con fft, multímetro, analizador lógico que decodifica i2c, spi y uart, generador de funciones y fuente con límite de corriente.

![generador, osciloscopio y multímetro](capturas/instrumentos.jpg)

cada chip trae su hoja de datos adentro del programa, sin internet, y puedes escribir verilog y ver como se convierte en compuertas y transistores.

el editor de placas hace lo que hacen los programas de pago: piezas por las dos caras, zonas de cobre, vías ciegas y enterradas, lágrimas, clases de red con voltaje y corriente, revisión de reglas mientras mueves las piezas, paneles, dedos dorados, vista 3d y los archivos para pedir la placa a jlcpcb. esta es una placa del esp32-p4, de 6 capas, ruteada desde cero adentro de silicio:

![placa del esp32-p4 en 3d](capturas/placa-3d.jpg)

![el editor de placas con la placa del esp32-p4](capturas/placa-editor.jpg)

tambien puedes pegar un chip sin cápsula en la placa con hilos de oro, mandar tu chip al espacio y ver cada cuanto lo botaría la radiación, y usar las mismas herramientas libres que usan las fundiciones (icarus, verilator, gtkwave, ngspice, klayout, freerouting y librelane). y está picaflor, un computador de 4 bits hecho con 386 transistores sueltos, sin ningún chip. aprietas PASO y suma 1, 3, 6, 10.

![picaflor, un computador hecho con 386 transistores](capturas/picaflor.jpg)

anda rápido en cualquier computador, también en notebooks sin tarjeta gráfica aparte. las placas se ven como si las hubiera diseñado una persona: los leds y resistencias que están en fila en tu protoboard quedan en fila en la placa, y las piezas iguales miran para el mismo lado.

![secuenciador de 10 leds con un 555 y un 74HC4017, ubicado por silicio](capturas/placa-leds.jpg)

## ejemplos

trae 46 proyectos que se abren andando: desde un led con un botón hasta un computador de 8 bits y un reloj que se pone en hora con los satélites. qué hace cada uno, sus piezas y su código están en [EJEMPLOS.md](EJEMPLOS.md), y con fotos más grandes en [silicio.app](https://silicio.app/ejemplos).

## pruébalo

baja [Silicio-2.0.0-instalar.exe](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-instalar.exe) (77 mb), o el [zip portable](https://github.com/franciscoaldun/silicio/releases/download/v2.0.0/Silicio-2.0.0-gratis-portable.zip) si no quieres instalar nada. la versión gratis trae todo, solo que no guarda, no exporta y no arma los archivos para la fábrica. windows 10/11 de 64 bits, cualquier procesador (celeron tambien), en español e inglés. funciona sin internet, salvo la ia. lo más probable es que windows diga "windows protegió su pc" porque el programa es nuevo: "más información" → "ejecutar de todas formas".

## premium

silicio premium es el mismo programa, pero guarda y exporta: tus proyectos, las placas de kicad, los gerber, los archivos para la fábrica y tus chips para la fundición. comprarlo es lo que me deja seguir trabajando en esto a tiempo completo.

- [silicio.app](https://silicio.app/comprar): us$24,99, un solo pago, tuyo para siempre en hasta 3 computadores. la clave te aparece ahí mismo y la activas con un botón. tienes 14 días para devolverlo.
- [microsoft store](https://apps.microsoft.com/detail/9PFK8C3LC5NB): se instala desde la store y se actualiza solo. si ya compraste silicio ahí, ya lo tienes, y la 2.0 te va a llegar como actualización.

la versión gratis ni siquiera trae el código que guarda, así que no tiene nada que desbloquear. tus ajustes siguen igual cuando te cambias.

## colegios

si haces clases de electrónica, sistemas digitales o arquitectura de computadores y lo quieres para una sala de computación, escríbeme a contacto@franciscoaldunate.cl. hay licencia para colegios y empresas.

## otras cosas

- no es código abierto, todos los derechos reservados ([licencia](LICENCIA.md)). lo que armes con silicio es tuyo.
- no junta tus datos. qué pasa por internet y por qué está en [privacidad](PRIVACIDAD.md).
- lo de terceros está en [TERCEROS.md](TERCEROS.md) y los cambios de cada versión en [CAMBIOS.md](CAMBIOS.md).
- constancia con fecha en zenodo: [2.0](https://doi.org/10.5281/zenodo.25618098), [1.0.1](https://doi.org/10.5281/zenodo.24134452) y [0.6.1](https://doi.org/10.5281/zenodo.23460025). las huellas sha-256 de cada archivo están en las [versiones](https://github.com/franciscoaldun/silicio/releases).

errores, ideas, lo que sea: abre un issue o escríbeme, leo todo.

francisco
