# silicio

[english](README.md) · **español**

hola, soy francisco, de chile. silicio es un simulador de circuitos que estoy haciendo desde octubre donde todo esta hecho de transistores, y te puedes acercar a cualquier chip hasta verlos conmutar. es como hacer zoom en google earth pero adentro de una cpu, esa fue la idea desde el primer dia.

[![cóndor, una computadora de 8 bits hecha de 6.609 transistores](capturas/condor.jpg)](https://github.com/franciscoaldun/silicio/releases/download/v1.0.1/Silicio-video-condor.mp4)

[ver el video (64 s)](https://github.com/franciscoaldun/silicio/releases/download/v1.0.1/Silicio-video-condor.mp4) · [versión gratis](https://github.com/franciscoaldun/silicio/releases/download/v1.2.0/Silicio-1.2.0-gratis-portable.zip) · [silicio premium](#premium)

## que hace

lo que más me enorgullece es cóndor, una computadora de 8 bits hecha de 6.609 transistores, unida con cables de verdad, corriendo fibonacci. te puedes acercar desde la placa a la cpu, de la cpu a las compuertas y de ahi a los transistores, y sigue funcionando en todos los niveles mientras la miras. tambien tiene un microscopio que muestra cada chip como silicio de verdad, con las capas de metal encendiéndose, y un botón que fabrica el chip capa por capa como en una fábrica.

![zoom dentro del divisor de frecuencia](capturas/zoom-infinito.jpg)

ademas sirve como protoboard normal. pones piezas reales (chips 74HC, el 555, amplificadores, pantallas lcd y oled, sensores, servos, 39 chips en total) y se portan como las de verdad: un led sin resistencia se quema, una entrada cmos al aire lee cualquier cosa, un chip sin gnd no funciona. cuando el circuito anda lo puedes exportar a kicad y hacer la placa de verdad.

![protoboard con un 74HC00](capturas/protoboard-74hc00.jpg)

trae un esp32-c3 y un arduino uno que corren código real. escribes en c, apretas F9 y se compila y corre dentro del chip simulado, con monitor serie. las pantallas y los sensores reciben el protocolo real bit por bit, asi que si tu i2c está malo, acá también.

![esp32-c3 con pantallas](capturas/esp32-pantallas.jpg)

tambien hay un pequeño laboratorio para medir todo: osciloscopio de 4 canales con fft, multímetro, analizador lógico que decodifica i2c, spi y uart, generador de funciones y fuente con límite de corriente.

![generador, osciloscopio y multímetro](capturas/instrumentos.jpg)

cada chip trae su hoja de datos adentro del programa, sin internet, y puedes escribir verilog y ver como se convierte en compuertas y transistores.

la versión 1.1 es para hacer cosas de verdad. el editor de placas ahora hace lo que hacen los programas de pago: piezas por las dos caras, zonas de cobre, vías ciegas y enterradas, lágrimas, clases de red con voltaje y corriente, revisión de reglas mientras mueves las piezas, paneles, dedos dorados, vista 3d y los archivos para pedir la placa a jlcpcb. esta es una placa del esp32-p4, de 6 capas, ruteada desde cero adentro de silicio:

![placa del esp32-p4 en 3d](capturas/placa-3d.jpg)

![el editor de placas con la placa del esp32-p4](capturas/placa-editor.jpg)

tambien puedes pegar un chip sin cápsula en la placa con hilos de oro, mandar tu chip al espacio y ver cada cuanto lo botaría la radiación, y usar las mismas herramientas libres que usan las fundiciones (icarus, verilator, gtkwave, ngspice, klayout, freerouting y librelane). y está picaflor, un computador de 4 bits hecho con 386 transistores sueltos, sin ningún chip. aprietas PASO y suma 1, 3, 6, 10.

![picaflor, un computador hecho con 386 transistores](capturas/picaflor.jpg)

la versión 1.2 es para que ande rápido en cualquier computador. las fotos realistas de las piezas antes ocupaban todos los núcleos de tu procesador un rato cada vez que abrías una protoboard; ahora los ejemplos ya las traen hechas, y lo pesado usa como mucho la mitad de los núcleos en el modo ahorro de windows. cuando nada se mueve silicio deja de redibujar, así que con la ventana quieta casi no usa el procesador y la batería del notebook dura más. las placas también se ven como si las hubiera diseñado una persona: los leds y resistencias que están en fila en tu protoboard quedan en fila en la placa, las piezas iguales miran para el mismo lado, 4 tornillos o ninguno, y armar los archivos para la fábrica es 2,6 veces más rápido.

![secuenciador de 10 leds con un 555 y un 74HC4017, ubicado por silicio](capturas/placa-leds.jpg)

## pruébalo

baja [Silicio-1.2.0-gratis-portable.zip](https://github.com/franciscoaldun/silicio/releases/download/v1.2.0/Silicio-1.2.0-gratis-portable.zip), descomprímelo y abre `silicio.exe`. la versión gratis trae todo, solo que no guarda ni exporta, asi que cuando la cierras tu circuito se pierde. windows 10/11 de 64 bits, cualquier procesador (celeron tambien), sin internet, en español e inglés. lo más probable es que windows diga "windows protegió su pc" porque el programa es nuevo: "más información" → "ejecutar de todas formas".

## premium

silicio premium es el mismo programa, pero guarda y exporta: tus proyectos, las placas de kicad, los gerber, los archivos para la fábrica y tus chips para la fundición. comprarlo es lo que me deja seguir trabajando en esto a tiempo completo.

- [microsoft store](https://apps.microsoft.com/detail/9PFK8C3LC5NB): silicio premium se instala desde la store y se actualiza solo. si ya compraste silicio ahí, ya lo tienes.
- itch.io (pronto): pagas y bajas silicio premium con tu clave.

premium es otra descarga: la versión gratis ni siquiera trae el código que guarda, así que no tiene nada que desbloquear. tus ajustes siguen igual cuando te cambias.

## colegios

si haces clases de electrónica, sistemas digitales o arquitectura de computadores y lo quieres para una sala de computación, escríbeme a contacto@franciscoaldunate.cl. hay licencia para colegios y empresas.

## otras cosas

- no es código abierto, todos los derechos reservados ([licencia](LICENCIA.md)). lo que armes con silicio es tuyo.
- no recopila ningún dato y solo se conecta a internet si tú se lo pides ([privacidad](PRIVACIDAD.md)).
- lo de terceros está en [TERCEROS.md](TERCEROS.md) y los cambios de cada versión en [CAMBIOS.md](CAMBIOS.md).
- constancia con fecha de cada versión en zenodo: [1.0.1](https://doi.org/10.5281/zenodo.24134452) y [0.6.1](https://doi.org/10.5281/zenodo.23460025). las huellas sha-256 de cada archivo están en las [versiones](https://github.com/franciscoaldun/silicio/releases).

errores, ideas, lo que sea: abre un issue o escríbeme, leo todo.

francisco
