# Cambios

## 2.0.0 — 24-12-2026 (de una idea al aparato encendido)
- Cuentas tu idea con palabras y la IA la lleva hasta el final: chip, dado, placa, armada y funcionando. Pregunta con botones lo
  que solo tú puedes decidir, y se ve en vivo lo que va haciendo, hasta el código del chip mientras lo escribe.
- Funciona con la IA que tengas: Claude, ChatGPT, Gemini o los modelos gratuitos de NVIDIA. Si uno deja de estar disponible, sigue
  con otro. Se ve cuánto lleva pensado, y lo que escribe a su manera se entiende igual.
- Minimízalo y sigue con lo tuyo: la IA termina igual, el invento se guarda solo, y el icono de la barra de tareas muestra cuánto
  lleva y te llama cuando terminó. Si se corta internet, espera y sigue.
- Una pantalla nueva y simple: seis etapas arriba, tu invento al centro y la conversación al lado. El Silicio de siempre, con
  todos sus paneles, está a un clic.
- Tu chip propio en la placa: el dado pegado con hilos de oro, simulado con cada uno de sus transistores.
- La placa en 3D con luz de verdad: se gira, se aprietan sus botones y se encienden sus luces.
- Al abrir Silicio, cuatro inventos terminados con su foto: un clic y los ves andando, con cada transistor trabajando. El más grande
  es Kronos, un reloj en hora con los satélites y un chip propio de 15.096 transistores (ejemplo 47).
- Editor de placas nuevo: se toca y se cambia cualquier pista, pieza, zona, texto o el borde, sin rehacer lo demás. Lo que se ve
  ahí es, pista por pista, lo que va en los archivos para la fábrica.
- Por dentro usa las herramientas libres que usan los ingenieros: Yosys, Freerouting, ngspice y KiCad. Se bajan solas la primera
  vez. Antes de fabricar, tres programas distintos revisan el diseño.
- Avisa lo que miraría alguien que sabe: un reloj que no se mueve, una luz sin su resistencia, una pata suelta, un botón que nadie
  ha probado, o qué segmento sobra cuando un número sale mal. Y antes de fabricar, lo que aquí funciona y de verdad no: 5 V en una
  pata de 3,3 V, que la queman, o una señal de 3,3 V que un chip de 5 V no alcanza a leer.
- Lo que compras entra en la placa: los hoyos de cada pieza van a su medida de fábrica, y la lista de compras dice qué pedir en la
  tienda («Módulo GT-U7», «TO-92 en orden E-B-C», «tiene que decir HCT»).
- Cambiar algo en un invento que ya tiene su placa no la rehace: lo nuevo se ubica al lado de lo que le toca y se une en segundos.
- Interruptores de encendido, diodos y reguladores en la alimentación de un chip; cada salida de un chip con su amplificador.
- Piezas nuevas: GPS, entrada USB-C, los 74HCT125 y 74HCT244 (pasan señales de 3,3 a 5 V), y más de noventa hojas de datos a mano.
- El motor de transistores es casi tres veces más rápido, y el dado de un chip grande se dibuja en un segundo.
- Silicio gratis hace el recorrido entero, de la idea a la placa armada y funcionando. Silicio Premium además guarda y exporta.
- Se compra y se activa sin salir del programa: pegas tu clave y Silicio baja Premium, se cierra un momento y vuelve abierto con todo.
- Apaga la luz de la pieza y mira tu invento alumbrar la mesa, con la luz de cada LED y cada número. La gráfica del computador limpia la
  imagen en un instante, y la vista 3D es de dos a seis veces más rápida.
- Cápsula de cerámica con ventana de vidrio para tu chip: se suelda como cualquier pieza y se ven el silicio y sus hilos de oro.
- Controles para lo que rodea al invento: la temperatura, la distancia, y taparle los satélites a un GPS.
- El mismo chip sale igual en cualquier computador, sea rápido o lento.
- Arreglos: compilar Verilog con espacios, tildes o eñes en el nombre del usuario o de la carpeta; la caída al apretar «Probar (Icarus)» o
  «Abrir en otra pestaña»; los módulos detrás de un interruptor, que a veces se quedaban sin alimentación; y las señales rápidas que
  pasan por un comparador o un amplificador, que perdían la mitad de sus pulsos.
- Si cierras Silicio desde la barra de tareas mientras escribes en otra parte, la
  barra espaciadora ya no contesta sola la pregunta de cierre ni la de guardar.
- El ESP32-C3 SuperMini se dibujaba en espejo (la fila de 5V, abajo) y en una placa no habría calzado. Las piezas nuevas ya son como la de
  verdad; tus proyectos de antes conservan su dibujo y sus cables, y al llevarlos a una placa quedan bien.

## 1.2.0 — 20-12-2026 (más rápido en cualquier computador, placas ordenadas y más seguro)
- Las fotos realistas de las piezas de los ejemplos vienen hechas: al abrir un ejemplo ya no se ocupa todo el procesador.
- Lo pesado (fotos de piezas, vista 3D) usa como mucho la mitad de los núcleos, en el modo ahorro de Windows: el computador
  sigue suave aunque tenga 2 o 4 núcleos.
- Con la ventana quieta Silicio deja de redibujar (casi no usa el procesador) y en pantallas de 120/144 Hz se queda en 60
  cuadros por segundo.
- Circuitos gigantes como Picaflor se dibujan el doble de rápido.
- Placas: las filas de LEDs, resistencias y botones de la protoboard quedan en fila en la placa, las piezas iguales miran
  igual, 4 tornillos o ninguno, el nombre de la placa ya no se corta, y armar los archivos para la fábrica es 2,6 veces
  más rápido.
- Silicio gratis ya no trae el código que guarda ni exporta: Premium es otra descarga (Microsoft Store; itch.io pronto).
- Un proyecto trucado que te manden no puede escribir archivos fuera de su carpeta, y el programa trae las protecciones de
  Windows contra ataques de memoria y DLL falsas (Control Flow Guard, CET).

## 1.1.0 — 16-12-2026 (Silicio Premium en la Microsoft Store y Silicio gratis)
- La versión de la Microsoft Store pasa a llamarse Silicio Premium. Quienes ya la compraron la reciben sin pagar de nuevo.
- Silicio gratis: todo funciona, pero no guarda ni exporta. Se pasa a Premium con una clave (Ayuda › Activar licencia).
- Placas profesionales: piezas por las dos caras, zonas de cobre y zonas prohibidas, vías ciegas, enterradas y microvías, lágrimas, clases de red con voltaje y corriente (IPC-2221), revisión de reglas mientras mueves piezas, cerco de vías para radiofrecuencia, fiduciales, paneles, STEP para la caja, contorno desde un DXF, logos y códigos QR en la serigrafía, dedos dorados y medios agujeros.
- Biblioteca de 15.468 huellas de KiCad y vías dentro del pad con las medidas de JLCPCB.
- Chip sin cápsula pegado en la placa con hilos de oro, simulado con sus transistores.
- Espacio y radiación: tu chip en órbita, golpes de partículas en vivo y cuántas fallas tendría, con triple redundancia.
- Herramientas profesionales libres dentro de Silicio: Icarus Verilog, Verilator, GTKWave, ngspice, KLayout, Freerouting y el flujo LibreLane.
- Transistores sueltos que funcionan de verdad: una compuerta NAND de 4 transistores (ejemplo 41) y Picaflor, un computador de 4 bits con 386 transistores (ejemplo 42).

## 1.0.1 — 10-11-2026 (en la Microsoft Store)
- Los programas del Arduino Uno y del ESP32-C3 se escriben y se compilan dentro de Silicio: aprietas F9 y corren.
- Compuertas lógicas en el esquemático, tutorial de bienvenida y vista de plano del montaje.
- Arreglada una caída al encender el microscopio.
- Versión de prueba nueva: todo funciona, pero no guarda ni exporta. «Comprar Silicio» lleva a la Microsoft Store.

## 1.0.0 — 05-11-2026 (primera versión en la Microsoft Store)
- Hojas de datos sin internet de cada chip y cada pieza.
- Montaje libre, sin protoboard, con cables que doblan donde quieras.
- Memorias de 32 KB (62256 y 28C256).
- Exportar el montaje a una placa de circuito impreso en KiCad.
- Arduino Uno R3 en la protoboard, con su ATmega328P a 16 MHz.

## 0.9 — 20 y 21-10-2026
- Microscopio: cada chip hecho de transistores se ve como silicio fabricado, y se puede fabricar capa por capa.
- Chips analógicos (amplificadores operacionales y comparadores), más chips 74HC, cristales, MOSFET, relojes I2C, sensores y servos.

## 0.8 — 20-10-2026
- Cóndor, una computadora de 8 bits hecha de transistores, unida con cables de verdad.

## 0.7 — 19-10-2026
- Una sola versión en español e inglés.
- Verilog en la interfaz, con editor de código.

## 0.6.2 — 19-10-2026
- Al tocar una etiqueta se iluminan las otras con el mismo nombre.

## 0.6.1 — 18-10-2026
- Corre en cualquier PC con Windows de 64 bits: antes exigía un procesador con AVX2 y no abría en Celeron ni Pentium.
- Al guardar, el proyecto ya no queda con la ruta completa como nombre.
- Licencia de uso nueva.
- El Z80 real pasa a un pack aparte, porque sus datos son de uso no comercial.

## 0.6 — 14-10-2026
- F5 simula el circuito que estás mirando.
- Velocidad: tiempo real (por omisión), cámara lenta o lo más rápido.
- Los cables que unen los niveles del mapa se ven en todos los niveles.
- Instrumentos: doble clic enciende la simulación y abre su panel.

## 0.5 — 14-10-2026
- Mapa con zoom infinito: los bloques y los chips muestran su circuito por dentro al acercarse, en el mismo lienzo.

## 0.4 — 14-10-2026
- Instrumentos de laboratorio, protoboard viva, corriente animada, voltajes en colores, piezas que se queman y avisos.
- Autoguardado, versiones guardadas, paleta de comandos (Ctrl+K), exportar imagen y diario de errores.
