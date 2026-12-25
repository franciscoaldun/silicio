# los 46 ejemplos de silicio

[english](EXAMPLES.md) · **español**

vienen dentro de [silicio](https://silicio.app), también en la versión gratis. cada uno se abre andando: puedes tocarlo, cambiarlo y mirar qué pasa. aquí está qué hace cada uno, qué piezas lleva y el programa que corre.

## Inventos con su propio chip

Placas terminadas, con su chip hecho en Silicio. Se ven en 3D, encendidas, y te puedes acercar hasta cada transistor.

### Cuatro NAND y un LED

[![Cuatro NAND y un LED](https://silicio.app/img/ej/43-3d-es-800.webp)](https://silicio.app/ejemplos/cuatro-nand-y-un-led)

Una placa con cuatro compuertas NAND y un LED que muestra el resultado.

Mueve el interruptor en la vista 3D y el LED se apaga solo cuando las dos entradas de su compuerta valen 1: esa es la regla de una NAND, y con esa sola compuerta se puede construir cualquier circuito digital.

Es la placa más simple de Silicio que recorre el camino entero, del esquema a la pieza montada, así que sirve para aprender el editor: mueve una pieza y mira cómo sus pistas la siguen.

- 1 chip: 74HC00
- 1 interruptor
- 1 resistencia: 1kΩ
- 1 LED: rojo
- 1 condensador: 100nF

### Contador Verilog con hilos de oro

[![Contador Verilog con hilos de oro](https://silicio.app/img/ej/44-3d-es-800.webp)](https://silicio.app/ejemplos/contador-verilog-con-hilos-de-oro)

Un contador de cuatro bits con su propio chip, escrito en diez líneas de Verilog. Un 555 da los pulsos, el chip suma uno con cada pulso, y cuatro LED muestran el número en binario: después del 15 (1111) vuelve a 0.

Silicio convierte ese Verilog en 206 transistores, dibuja el dado de 0,61 × 0,52 mm, y lo pega en la placa con hilos de oro, sin cápsula. En la vista del chip puedes ver cada transistor encenderse mientras cuenta.

- 7 resistencias: 4 × 470 Ω, 1kΩ, 68kΩ, 10kΩ
- 4 LED: rojo, verde, amarillo, azul
- 2 condensadores: 100nF
- 1 chip propio
- 1 chip: NE555
- 1 condensador electrolítico: 1µF

<details><summary>contador.v</summary>

```verilog
// Contador de cuatro bits: cada pulso del reloj suma uno. De 15 (1111) vuelve a 0.
module contador(
    input clk,            // el pulso del 555
    input rst,            // en 1 lo deja en cero (llega solo al encender)
    output reg [3:0] q    // el número, en binario
);
    always @(posedge clk or posedge rst)
        if (rst) q <= 0;
        else q <= q + 1;
endmodule
```

</details>

### Maule-4 ALU y 18 hilos de oro

[![Maule-4 ALU y 18 hilos de oro](https://silicio.app/img/ej/45-3d-es-800.webp)](https://silicio.app/ejemplos/maule-4-alu-y-18-hilos-de-oro)

Maule-4 es una unidad aritmética y lógica de cuatro bits: la parte de un procesador que hace las cuentas. Con ocho interruptores eliges los números A y B, y con otros dos la operación: sumar, restar, XOR o AND.

Cuatro LED muestran el resultado, el quinto avisa el acarreo o el préstamo, y el sexto se prende cuando el resultado es cero. No usa reloj: cambias un interruptor y la respuesta cambia al instante.

El chip es propio, está escrito en Verilog, y va unido al cobre con 18 hilos de oro.

- 10 interruptores
- 6 resistencias: 1kΩ
- 6 LED: 4 × rojo, amarillo, verde
- 2 condensadores: 100nF
- 1 chip propio
- 1 chip: 74HC04

<details><summary>maule4.v</summary>

```verilog
// MAULE-4 | Unidad aritmética y lógica de 4 bits sin reloj.
// SW1..4 = A (bit 0 primero), SW5..8 = B, SW9..10 = operación.
// D1..4 = resultado, D5 = acarreo o préstamo, D6 = cero.
module maule4(input [3:0] a, b, input [1:0] op, output [3:0] y, output c, z);
    wire [3:0] rhs = b ^ {4{op[0]}};
    wire [4:0] suma = {1'b0, a} + {1'b0, rhs} + {4'b0, op[0]};
    assign y = op[1] ? (op[0] ? (a & b) : (a ^ b)) : suma[3:0];
    assign c = (~op[1]) & (suma[4] ^ op[0]);
    assign z = ~(|y);
endmodule
```

</details>

### Talca-E8 corrector de errores

[![Talca-E8 corrector de errores](https://silicio.app/img/ej/46-3d-es-800.webp)](https://silicio.app/ejemplos/talca-e8-corrector-de-errores)

Talca-E8 corrige errores, como lo hacen las memorias de los servidores y las sondas espaciales. Recibe ocho bits: cuatro son el dato y cuatro son de control (un código de Hamming con paridad global).

Con ocho interruptores dañas un bit a propósito, y los cuatro LED del dato siguen mostrando el número correcto mientras el quinto avisa que hubo una corrección.

Si dañas dos bits, ya no se puede arreglar, y el sexto LED lo dice en vez de entregar un dato falso.

- 8 interruptores
- 6 resistencias: 1kΩ
- 6 LED: 4 × amarillo, verde, rojo
- 2 condensadores: 100nF
- 1 chip propio
- 1 chip: 74HC04

<details><summary>talca8.v</summary>

```verilog
// TALCA-E8 | corrector de un error, detector de dos
// Paridad par y posiciones 1,2,4 de control. rx[7] es la paridad global.
module talca8(input [7:0] rx, output [3:0] dato, output corregido, output doble);
  wire [2:0] s;
  assign s[0] = rx[0] ^ rx[2] ^ rx[4] ^ rx[6];
  assign s[1] = rx[1] ^ rx[2] ^ rx[5] ^ rx[6];
  assign s[2] = rx[3] ^ rx[4] ^ rx[5] ^ rx[6];
  assign corregido = ^rx;
  assign doble = (|s) & ~corregido;
  assign dato[0] = rx[2] ^ (corregido & (s == 3));
  assign dato[1] = rx[4] ^ (corregido & (s == 5));
  assign dato[2] = rx[5] ^ (corregido & (s == 6));
  assign dato[3] = rx[6] ^ (corregido & (s == 7));
endmodule
```

</details>

### Kronos, reloj en hora con los satélites

[![Kronos, reloj en hora con los satélites](https://silicio.app/img/ej/47-3d-es-800.webp)](https://silicio.app/ejemplos/kronos-reloj-en-hora-con-los-satelites)

Kronos es el invento más completo de Silicio: un reloj que se pone en hora solo con los satélites GPS. Su chip propio tiene 15.096 transistores y se escribió en Verilog.

Cada segundo parte con el pulso del GPS; mientras lo recibe, mide cuánto se equivoca su propio cristal, y si se queda sin satélites sigue solo y se corrige con lo que aprendió. Un DS3231 con pila guarda la hora y la temperatura.

La placa mide 143 mm, lleva 142 piezas y 7 metros de cobre, con seis dígitos rojos para la hora, cuatro azules para la temperatura y un aro de 60 LED para los segundos.

Puedes apagar la luz de la pieza, girarlo, quitarle la señal de los satélites, y acercarte desde la mesa hasta un transistor.

- 62 LED: 60 × rojo, verde, amarillo
- 19 transistores N: 2N7000
- 18 resistencias: 8 × 120 Ω, 3 × 10kΩ, 2 × 5.1kΩ, 2 × 10MΩ, 2 × 330kΩ, 100kΩ
- 15 condensadores: 10 × 100nF, 4 × 22pF, 10nF
- 10 dígitos de 7 segmentos
- 7 chips: 3 × 74HC164, 74HCU04, 74HCT125, 74HC4060, 74HC244
- 2 cristales: 32,768 kHz
- 2 pulsadores
- 1 conector USB-C
- 1 condensador electrolítico: 100µF
- 1 chip propio
- 1 receptor GPS
- 1 diodo: 1N4148
- 1 reloj DS3231
- 1 interruptor

<details><summary>kronos.v</summary>

```verilog
// Kronos: un reloj que se pone en hora con los relojes atómicos de los satélites GPS.
//  - Cada segundo parte con el pulso del GPS. Mientras lo escucha, mide cuántos ciclos de más o de menos da su cuarzo.
//  - Si se queda sin satélites, sigue solo y corrige su cuarzo con lo que aprendió.
//  - Guarda la hora en un DS3231 con pila: aunque lo desenchufen, no la pierde. De ahí saca también la temperatura.
//  - Seis números para la hora, cuatro para la temperatura y un aro de 60 luces que se llena con los segundos.
// Como en los relojes de pulsera, casi todo está quieto: cada parte tiene su propio compás y solo late cuando le toca.
module kronos(
  input  wire clk, rst,                    // 32768 Hz
  input  wire gps_rx, pps,                 // del receptor GPS (NMEA a 9600 baudios y un pulso por segundo)
  input  wire btn_h, btn_m, verano,        // botones y horario de verano
  input  wire sda,                         // línea de datos del DS3231
  output reg  scl,
  output reg  sda_baja,                    // 1: tira la línea de datos a tierra (con un transistor afuera)
  output wire [7:0] luz,                   // 8 cables para todas las luces: a b c d e f g punto, u ocho luces del aro
  output wire turno, output reg paso_t,    // a quién le toca: un 1 que avanza por tres 74HC164 (18 turnos)
  output wire latido                       // para el perro guardián
);
  // ---------------------------------------------------------------- lo que late siempre (32768 Hz)
  reg rx1, rx2, pp1, pp2, pp3;
  always @(posedge clk or posedge rst)
    if (rst) begin rx1<=1; rx2<=1; pp1<=0; pp2<=0; pp3<=0; end
    else begin rx1<=gps_rx; rx2<=rx1; pp1<=pps; pp2<=pp1; pp3<=pp2; end
  wire pps_sube = pp2 & ~pp3;

  // el segundo: manda el pulso del GPS; sin él, el cuarzo corregido con lo que aprendió
  reg [15:0] div; reg hay_pps;
  reg [5:0] n64; reg signed [6:0] suma_err, err;    // ciclos de más en 64 segundos: 1 ciclo = 0,48 partes por millón
  wire signed [6:0] desvio = div[6:0] + 7'd1;       // lo que sobra o falta para 32768 (cerca del segundo)
  wire cerca = (div[15:6]==10'b0111111111) || (div[15:6]==10'b1000000000);
  wire [6:0] cuanto = err[6] ? (~err + 7'd1) : err;
  wire toca = ({1'b0,n64} < cuanto);                // este segundo lleva un ciclo más (o uno menos)
  wire fin_solo = !hay_pps && ((div==16'h8000) || (div==16'h7FFF && !(toca && !err[6])) || (div==16'h7FFE && toca && err[6]));
  wire perdido = hay_pps && (div==16'd34000);       // se fueron los satélites: ya van 34000 ciclos sin pulso
  wire segundo = pps_sube ? (div[15] | div[14]) : (perdido | fin_solo);
  wire acepta_m;
  always @(posedge clk or posedge rst)
    if (rst) begin div<=0; hay_pps<=0; end
    else if (pps_sube) begin div<=0; hay_pps<=1; end
    else if (acepta_m) div<=0;
    else if (perdido) begin div<=16'd1233; hay_pps<=0; end
    else if (fin_solo) div<=0;
    else div <= div + 16'd1;
  assign latido = div[11];

  // lo que aprende: late una vez por segundo, a mitad de ciclo, cuando todo está quieto
  reg ck_cal;
  always @(negedge clk or posedge rst) if (rst) ck_cal<=0; else ck_cal <= pps_sube | perdido | fin_solo;
  always @(posedge ck_cal or posedge rst)
    if (rst) begin n64<=0; suma_err<=0; err<=0; end
    else if (pps_sube) begin
      if (hay_pps && cerca) begin
        n64 <= n64 + 6'd1;
        if (n64==6'd63) begin err <= suma_err + desvio; suma_err<=0; end
        else suma_err <= suma_err + desvio;
      end else begin n64<=0; suma_err<=0; end
    end
    else if (perdido) begin n64<=0; suma_err<=0; end
    else n64<=n64+6'd1;

  // ---------------------------------------------------------------- receptor serie: 9600 baudios (256/75 ciclos por bit)
  // solo late mientras llega una letra
  reg ocupado, abre; reg [8:0] t; reg [3:0] nbit; reg [7:0] sh; reg byte_ok;
  always @(negedge clk or posedge rst) if (rst) abre<=1; else abre <= ocupado | ~rx2 | byte_ok;
  wire ck_u = clk & abre;
  always @(posedge ck_u or posedge rst)
    if (rst) begin ocupado<=0; t<=0; nbit<=0; sh<=0; byte_ok<=0; end
    else begin
      byte_ok <= 0;
      if (!ocupado) begin
        if (!rx2) begin ocupado<=1; t<=9'd309; nbit<=0; end
      end else if (t <= 9'd75) begin
        t <= t + 9'd181;
        if (nbit==4'd8) begin ocupado<=0; byte_ok<=rx2; end
        else begin sh <= {rx2, sh[7:1]}; nbit <= nbit + 4'd1; end
      end else t <= t - 9'd75;
    end

  // la frase RMC del GPS, con su suma de control: late una vez por letra
  reg en_frase, es_rmc, valida, fin, alta_ok, nh, cargar;
  reg [2:0] pos; reg [1:0] campo; reg [2:0] nd;
  reg [7:0] suma;
  reg [23:0] hora_rx;
  wire [3:0] hex = sh[6] ? (sh[3:0] + 4'd9) : sh[3:0];
  wire es_digito = (sh[7:4]==4'h3) && (sh[3:0]<=4'd9);
  always @(posedge byte_ok or posedge rst)
    if (rst) begin en_frase<=0; es_rmc<=0; valida<=0; fin<=0; alta_ok<=0; pos<=0; campo<=0; nd<=0; suma<=0; nh<=0; hora_rx<=0; cargar<=0; end
    else begin
      cargar <= 0;
      if (sh==8'h24) begin en_frase<=1; es_rmc<=1; valida<=0; fin<=0; pos<=0; campo<=0; nd<=0; suma<=0; nh<=0; end
      else if (en_frase) begin
        if (fin) begin
          if (!nh) begin alta_ok <= (hex==suma[7:4]); nh<=1; end
          else begin en_frase<=0; cargar <= alta_ok && (hex==suma[3:0]) && es_rmc && valida && (nd==3'd6); end
        end else if (sh==8'h2A) fin<=1;
        else begin
          suma <= suma ^ sh;
          if (pos!=3'd5) pos <= pos + 3'd1;
          if (pos==3'd2 && sh!=8'h52) es_rmc<=0;
          if (pos==3'd3 && sh!=8'h4D) es_rmc<=0;
          if (pos==3'd4 && sh!=8'h43) es_rmc<=0;
          if (sh==8'h2C) begin if (campo!=2'd3) campo <= campo + 2'd1; end
          else if (campo==2'd1 && nd!=3'd6 && es_digito) begin hora_rx <= {hora_rx[19:0], sh[3:0]}; nd <= nd + 3'd1; end
          else if (campo==2'd2 && sh==8'h41) valida<=1;
        end
      end
    end

  // ---------------------------------------------------------------- botones: 64 miradas por segundo; mantenerlos apretados repite
  reg bh1, bh2, bm1, bm2; reg [5:0] rep;
  wire repite = (rep==6'd63);
  wire sube_h = (bh1 & ~bh2) | (repite & bh2);
  wire sube_m = (bm1 & ~bm2) | (repite & bm2);
  wire ck_b = div[8];
  always @(posedge ck_b or posedge rst)
    if (rst) begin bh1<=0; bh2<=0; bm1<=0; bm2<=0; rep<=0; end
    else begin
      bh1<=btn_h; bh2<=bh1; bm1<=btn_m; bm2<=bm1;
      if (!(bh1|bm1)) rep<=0;
      else if (repite) rep<=6'd48;
      else rep<=rep+6'd1;
    end

  // ---------------------------------------------------------------- la hora: cinco cosas la cambian, y pasan de a una
  reg p_seg, v_carga, v_h, v_m, v_pila;             // pendiente o ya visto
  reg h_seg, h_carga, h_h, h_m, h_pila;             // la que pasa ahora
  reg viene, ck_hora;
  reg pila;                                          // llegó un dato de la hora guardada
  wire libre = ~viene & ~ck_hora;
  wire q_carga = cargar & ~v_carga, q_h = sube_h & ~v_h, q_m = sube_m & ~v_m, q_pila = pila & ~v_pila;
  wire a_seg = libre & p_seg, a_carga = libre & ~p_seg & q_carga, a_pila = libre & ~p_seg & ~q_carga & q_pila;
  wire a_h = libre & ~p_seg & ~q_carga & ~q_pila & q_h;
  assign acepta_m = libre & ~p_seg & ~q_carga & ~q_pila & ~q_h & q_m;
  always @(posedge clk or posedge rst)
    if (rst) begin p_seg<=0; v_carga<=0; v_h<=0; v_m<=0; v_pila<=0; h_seg<=0; h_carga<=0; h_h<=0; h_m<=0; h_pila<=0; viene<=0; ck_hora<=0; end
    else begin
      p_seg <= segundo | (p_seg & ~a_seg);
      v_carga <= cargar & (v_carga | a_carga);
      v_h <= sube_h & (v_h | a_h);
      v_m <= sube_m & (v_m | acepta_m);
      v_pila <= pila & (v_pila | a_pila);
      viene <= a_seg | a_carga | a_h | acepta_m | a_pila;
      if (libre) begin h_seg<=a_seg; h_carga<=a_carga; h_h<=a_h; h_m<=acepta_m; h_pila<=a_pila; end
      ck_hora <= viene;
    end

  reg [1:0] ht; reg [3:0] hu; reg [2:0] mt; reg [3:0] mu; reg [2:0] st; reg [3:0] su;   // UTC, en decimal
  reg [1:0] fresco;                                  // hora válida en los últimos 3 segundos
  wire luz_gps = (fresco!=2'd0);                     // quién manda: los satélites, o el cuarzo solo
  reg [2:0] paso; reg cierra; reg [7:0] d;
  wire fin_s = (su==4'd9) && (st>=3'd5);
  wire fin_m = (mu==4'd9) && (mt==3'd5);
  wire suma_m = h_m | (h_seg & fin_s), suma_h = h_h | (h_seg & fin_s & fin_m);
  always @(posedge ck_hora or posedge rst)
    if (rst) begin ht<=0; hu<=0; mt<=0; mu<=0; st<=0; su<=0; fresco<=0; end
    else begin
      if (h_carga) fresco<=2'd3; else if (h_seg && luz_gps) fresco<=fresco-2'd1;
      if (h_carga) begin ht<=hora_rx[21:20]; hu<=hora_rx[19:16]; mt<=hora_rx[14:12]; mu<=hora_rx[11:8]; st<=hora_rx[6:4]; su<=hora_rx[3:0]; end
      else if (h_pila) begin
        if (cierra) begin ht<=d[5:4]; hu<=d[3:0]; end
        else if (paso==3'd7) begin mt<=d[6:4]; mu<=d[3:0]; end
        else begin st<=d[6:4]; su<=d[3:0]; end
      end else begin
        if (h_m) begin st<=0; su<=0; end
        else if (h_seg) begin
          if (su==4'd9) begin su<=0; if (st>=3'd5) st<=0; else st<=st+3'd1; end
          else su<=su+4'd1;
        end
        if (suma_m) begin
          if (mu==4'd9) begin mu<=0; if (mt==3'd5) mt<=0; else mt<=mt+3'd1; end
          else mu<=mu+4'd1;
        end
        if (suma_h) begin
          if (ht==2'd2 && hu==4'd3) begin ht<=0; hu<=0; end
          else if (hu==4'd9) begin hu<=0; ht<=ht+2'd1; end
          else hu<=hu+4'd1;
        end
      end
    end

  // ---------------------------------------------------------------- DS3231 por I2C, una vez por segundo
  // al partir lee la hora guardada; con satélites la vuelve a grabar cada hora; el resto del tiempo, la temperatura.
  // Late solo en su ventana: 32 ms después del segundo, y 32 ms más para dejar todo listo para la próxima
  localparam TEMP=2'd0, LEER=2'd1, GRABAR=2'd2;
  localparam PARTE=2'd0, MANDA=2'd1, RECIBE=2'd2, TERMINA=2'd3;
  reg ck_i;
  wire ventana = (div[15:12]==4'd0) && (div[11]^div[10]);   // 1024 a 3071
  always @(posedge clk or posedge rst) if (rst) ck_i<=0; else ck_i <= ventana & ~ck_i;
  wire descansa = div[11];
  reg hecho, leida, falta; reg [1:0] prog; reg [3:0] nb; reg [1:0] ph;
  reg [6:0] resto; reg [3:0] t10; reg menos, cuenta; reg [1:0] cuartos;   // grados y cuartos de grado
  reg [1:0] tipo; reg [7:0] dato; reg ultimo;
  always @(*) begin
    tipo = MANDA; dato = 8'hD0; ultimo = 0;
    if (paso==3'd0) tipo = PARTE;
    else if (paso==3'd1) dato = 8'hD0;
    else if (paso==3'd2) dato = (prog==TEMP) ? 8'h11 : 8'h00;
    else if (prog==GRABAR) begin
      case (paso)
        3'd3: dato = {1'b0, st, su};
        3'd4: dato = {1'b0, mt, mu};
        3'd5: dato = {2'b0, ht, hu};
        default: tipo = TERMINA;
      endcase
    end else begin
      case (paso)
        3'd3: tipo = PARTE;
        3'd4: dato = 8'hD1;
        3'd5: tipo = RECIBE;
        3'd6: begin tipo = RECIBE; ultimo = (prog==TEMP); end
        default: begin tipo = (prog==TEMP) ? TERMINA : RECIBE; ultimo = 1; end
      endcase
    end
    if (cierra) tipo = TERMINA;
  end
  always @(posedge ck_i or posedge rst)
    if (rst) begin hecho<=0; leida<=0; falta<=1; prog<=LEER; paso<=0; nb<=0; ph<=0; d<=0; scl<=1; sda_baja<=0; cierra<=0; pila<=0;
                   resto<=0; t10<=0; menos<=0; cuenta<=0; cuartos<=0; end
    else if (descansa) begin
      hecho<=0; paso<=0; nb<=0; ph<=0; cierra<=0; scl<=1; sda_baja<=0; pila<=0;
      if ({mt,mu}==7'd59 && !hecho) falta<=1;        // al terminar la hora, toca grabarla de nuevo
      prog <= !leida ? LEER : (falta && luz_gps) ? GRABAR : TEMP;
    end
    else begin
      if (cuenta) begin if (resto>=7'd10) begin resto<=resto-7'd10; t10<=t10+4'd1; end else cuenta<=0; end
      if (!hecho) begin
        ph <= ph + 2'd1;
        case (tipo)
          PARTE: case (ph)
            2'd0: sda_baja<=0;
            2'd1: scl<=1;
            2'd2: sda_baja<=1;
            2'd3: begin scl<=0; paso<=paso+3'd1; nb<=0; end
          endcase
          TERMINA: case (ph)
            2'd0: begin sda_baja<=1; pila<=0; end
            2'd1: scl<=1;
            2'd2: sda_baja<=0;
            2'd3: begin hecho<=1; if (prog==LEER) leida<=1; if (prog==GRABAR) falta<=0; end
          endcase
          default: case (ph)
            2'd0: begin
              if (tipo==MANDA) sda_baja <= (nb==4'd8) ? 1'b0 : ~dato[3'd7 - nb[2:0]];
              else sda_baja <= (nb==4'd8) ? ~ultimo : 1'b0;
              pila<=0;
            end
            2'd1: scl<=1;
            2'd2: if (tipo==RECIBE && nb!=4'd8) d<={d[6:0], sda};
            2'd3: begin
              scl<=0;
              if (nb==4'd8) begin
                nb<=0;
                if (tipo==RECIBE) begin
                  if (prog==LEER) begin pila<=~luz_gps; if (paso==3'd7) cierra<=1; end
                  else if (paso==3'd5) begin resto <= d[7] ? ~d[6:0] : d[6:0]; menos<=d[7]; t10<=0; end
                  else begin cuartos <= menos ? (2'd0 - d[7:6]) : d[7:6]; cuenta<=1; if (menos && d[7:6]==2'd0) resto<=resto+7'd1; end
                end
                if (paso!=3'd7) paso<=paso+3'd1;
              end else nb<=nb+4'd1;
            end
          endcase
        endcase
      end
    end

  // ---------------------------------------------------------------- hora de Chile: UTC-3 en verano, UTC-4 en invierno
  wire [4:0] hbin = (ht==2'd2 ? 5'd20 : ht==2'd1 ? 5'd10 : 5'd0) + {1'b0,hu};
  wire [4:0] off = verano ? 5'd3 : 5'd4;
  wire [4:0] loc = (hbin>=off) ? (hbin - off) : (hbin + (5'd24 - off));
  wire [1:0] lt = (loc>=5'd20) ? 2'd2 : (loc>=5'd10) ? 2'd1 : 2'd0;
  wire [4:0] lur = loc - (lt==2'd2 ? 5'd20 : lt==2'd1 ? 5'd10 : 5'd0);

  // ---------------------------------------------------------------- 18 turnos: 8 grupos del aro (0 a 7) y 10 números (8 a 17)
  // cada turno dura 24 ciclos: todo se repasa 76 veces por segundo
  reg [4:0] fase; reg ck_t; reg ver;
  always @(posedge clk or posedge rst)
    if (rst) begin fase<=0; ck_t<=0; paso_t<=0; ver<=0; end
    else begin
      fase <= (fase==5'd23) ? 5'd0 : fase + 5'd1;
      ck_t <= (fase==5'd0);
      paso_t <= (fase>=5'd3) && (fase<5'd12);
      ver <= (fase>=5'd4) && (fase!=5'd23);          // apagado mientras cambia el turno: no quedan sombras
    end
  reg [4:0] cual;
  always @(posedge ck_t or posedge rst) if (rst) cual<=5'd17; else cual <= (cual==5'd17) ? 5'd0 : cual + 5'd1;
  assign turno = (cual==5'd0);

  // los números
  wire [3:0] decimo = (cuartos==2'd0) ? 4'd0 : (cuartos==2'd1) ? 4'd2 : (cuartos==2'd2) ? 4'd5 : 4'd7;
  wire bajo10 = menos && (t10!=4'd0);                // -10 o menos: signo, dos cifras y sin décimas
  localparam MENOS=4'd10, CE=4'd11, NADA=4'd15;
  reg [3:0] val;
  always @(*) case (cual[3:0])
    4'd8: val = {2'b0,lt};
    4'd9: val = lur[3:0];
    4'd10: val = {1'b0,mt};
    4'd11: val = mu;
    4'd12: val = {1'b0,st};
    4'd13: val = su;
    4'd14: val = menos ? MENOS : (t10==4'd0) ? NADA : t10;
    4'd15: val = bajo10 ? t10 : resto[3:0];
    4'd0: val = bajo10 ? resto[3:0] : decimo;
    default: val = CE;
  endcase
  reg [6:0] s;
  always @(*) case (val)
    4'd0: s=7'b0111111; 4'd1: s=7'b0000110; 4'd2: s=7'b1011011; 4'd3: s=7'b1001111;
    4'd4: s=7'b1100110; 4'd5: s=7'b1101101; 4'd6: s=7'b1111101; 4'd7: s=7'b0000111;
    4'd8: s=7'b1111111; 4'd9: s=7'b1101111; 4'd10: s=7'b1000000; 4'd11: s=7'b0111001;
    default: s=7'b0000000;
  endcase
  wire punto = (cual==5'd9) || (cual==5'd11) || (cual==5'd15 && !bajo10);

  // el aro: se llenan tantas luces como segundos van. En el último grupo sobran cuatro lugares: ahí van las luces de quién manda
  wire [5:0] seg_bin = {st,3'b0} + {2'b0,st,1'b0} + {2'b0,su};
  wire es_aro = (cual[4:3]==2'd0);
  wire lleno = (cual[2:0] < seg_bin[5:3]), este = (cual[2:0] == seg_bin[5:3]);
  wire [7:0] hasta = 8'hFF >> (3'd7 - seg_bin[2:0]);
  wire [7:0] arco = lleno ? 8'hFF : este ? hasta : 8'h00;
  wire [7:0] arco_u = (cual[2:0]==3'd7) ? {2'b00, ~luz_gps, luz_gps, arco[3:0]} : arco;
  assign luz = !ver ? 8'd0 : es_aro ? arco_u : {punto, s};
endmodule
```

</details>

## Transistores a la vista

Compuertas, memorias y computadores enteros, dibujados con todos sus transistores.

### Compuertas de transistores

[![Compuertas de transistores](https://silicio.app/img/ej/01-chip-es-800.webp)](https://silicio.app/ejemplos/compuertas-de-transistores)

Prueba cada compuerta: cambia los interruptores y mira los LEDs. Acércate a una compuerta (Ctrl + rueda, o doble clic) para ver sus transistores.

- 6 bloques
- 6 LED
- 2 interruptores

### Reloj de cuarzo

[![Reloj de cuarzo](https://silicio.app/img/ej/02-chip-es-800.webp)](https://silicio.app/ejemplos/reloj-de-cuarzo)

Reloj digital de cuarzo hecho con transistores: oscilador de 32.768 Hz -> divisor -> segundos y minutos -> displays.

- 11 bloques
- 4 dígitos de 7 segmentos
- 2 osciloscopios
- 1 pulsador
- 1 reinicio al encender
- 1 LED

### Cóndor: computadora de 8 bits de transistores

[![Cóndor: computadora de 8 bits de transistores](https://silicio.app/img/ej/13-chip-es-800.webp)](https://silicio.app/ejemplos/condor-computadora-de-8-bits-de-transistores)

Una computadora completa hecha de transistores: la CPU Cóndor, la ROM con el programa, el reloj, el botón de reset, 8 interruptores de entrada y 8 LEDs con dos displays de salida.

Acércate a cualquier chip con la rueda del mouse para ver sus bloques, y sigue acercándote hasta llegar a los transistores.

- 9 interruptores
- 8 LED
- 4 bloques
- 2 pulsadores
- 2 visores hexadecimales
- 2 puntas de prueba
- 1 generador de reloj
- 1 reinicio al encender

### Sumador completo de 1 bit

[![Sumador completo de 1 bit](https://silicio.app/img/ej/28-chip-es-800.webp)](https://silicio.app/ejemplos/sumador-completo-de-1-bit)

Cómo suma un computador: un sumador completo junta dos bits (A y B) y el acarreo que viene de la columna anterior (Cin).

La suma S vale 1 si hay un número impar de unos (dos XOR) y el acarreo Cout vale 1 si hay dos o más (dos AND y un OR). Con 8 de estos en fila se suman números de 8 bits. Enciende con F5 y cambia los interruptores.

- 5 bloques
- 3 interruptores
- 2 LED

### Memoria de 1 bit (latch SR con dos NAND)

[![Memoria de 1 bit (latch SR con dos NAND)](https://silicio.app/img/ej/29-chip-es-800.webp)](https://silicio.app/ejemplos/memoria-de-1-bit-latch-sr-con-dos-nand)

La memoria más simple: dos compuertas NAND que se alimentan una a la otra. Apretar /S (poner) deja Q en 1; apretar /R (borrar) la deja en 0; sin apretar nada, el circuito se queda con lo último: recuerda un bit.

Las entradas son activas en 0 (el pulsador entrega 0 mientras lo aprietas). Así se arman los registros y la memoria de un procesador. Enciende con F5 y mantén apretado cada pulsador con el mouse.

- 2 pulsadores
- 2 bloques
- 2 LED

### Contador binario de 4 bits

[![Contador binario de 4 bits](https://silicio.app/img/ej/30-chip-es-800.webp)](https://silicio.app/ejemplos/contador-binario-de-4-bits)

Contar en binario: cada divisor por 2 (un flip-flop D con su salida negada de vuelta a la entrada) cambia en cada flanco de subida de su reloj.

El primero recibe el reloj de 2 Hz; cada uno de los otros toma como reloj la salida negada del anterior, así cambia cuando el anterior vuelve de 1 a 0. Los LEDs muestran el número: 1, 2, 4 y 8. Enciende con F5.

Doble clic en un divisor para ver su flip-flop y sus transistores.

- 4 bloques
- 4 LED
- 1 generador de reloj

### Compuerta NAND con pila, botones y LEDs

[![Compuerta NAND con pila, botones y LEDs](https://silicio.app/img/ej/41-montaje-es-800.webp)](https://silicio.app/ejemplos/compuerta-nand-con-pila-botones-y-leds)

Así funciona por dentro una compuerta NAND, la pieza con la que se puede armar un computador entero: cuatro transistores MOSFET y nada más.

Arriba, dos BS250 (canal P) unen la salida al + de la pila: cada uno conduce cuando su entrada está en 0.

Abajo, dos 2N7000 (canal N) en fila unen la salida al −: conducen cuando su entrada está en 1, y como están uno detrás del otro, solo bajan la salida cuando A y B están en 1 a la vez.

Por eso el LED verde (la salida) se apaga solo con los dos botones apretados: NO (A y B). Los botones tienen retención: un clic los deja apretados y otro los suelta.

Los LEDs amarillo (A) y azul (B) muestran las entradas; las resistencias de 10 kΩ las dejan en 0 cuando el botón está suelto. Enciende con F5 y prueba las cuatro combinaciones.

Pasa el mouse por las patas para ver qué es cada una; con la vista de voltajes (V) se ve qué transistores conducen.

- 5 resistencias: 3 × 1kΩ, 2 × 10kΩ
- 3 LED: amarillo, azul, verde
- 2 pulsadores
- 2 transistores P
- 2 transistores N: 2N7000
- 1 pila de 9 V

### Picaflor, computador de 4 bits

[![Picaflor, computador de 4 bits](https://silicio.app/img/ej/42-chip-es-800.webp)](https://silicio.app/ejemplos/picaflor-computador-de-4-bits)

Picaflor es un computador de 4 bits hecho solo con transistores sueltos, sin ningún chip: 193 BS250 (canal P) y 193 2N7000 (canal N).

Cada compuerta es una celda de transistores que se repite igual, como en un chip de verdad, y los recuadros de color separan sus partes. El reloj: el botón PASO hace una instrucción y REINICIO vuelve todo a 0.

El contador de programa: dos flip-flops D que dicen qué instrucción toca (sus LEDs muestran el número).

La memoria del programa: 4 instrucciones de 5 bits; cada bit es un interruptor con su transistor (a la derecha = 1) y el LED naranjo de cada fila se enciende cuando le toca. El primer bit es la operación (0 = CARGA n:

A = n; 1 = SUMA n: A = A + n) y los otros cuatro son el número n. La unidad aritmética: un sumador de 4 bits hecho con NAND. El registro A: cuatro flip-flops D que guardan el resultado en cada PASO y lo muestran en sus LEDs.

El programa que trae hace A = 1, A + 2, A + 3 y A + 4: enciende con F5, aprieta PASO y mira cómo el registro A muestra 1, 3, 6 y 10.

Mueve los interruptores de la memoria para escribir tu propio programa; con la vista de voltajes (V) se ve qué transistores conducen.

- 213 transistores N: 2N7000
- 193 transistores P
- 28 resistencias: 21 × 330 Ω, 7 × 10kΩ
- 21 LED: 6 × verde, 5 × amarillo, 4 × naranjo, 4 × rojo, 2 × azul
- 20 interruptores
- 2 pulsadores
- 1 fuente de laboratorio

## En la protoboard

Montajes para aprender armando, con el valor de cada pieza y sus cables.

### LED y pulsador

[![LED y pulsador](https://silicio.app/img/ej/04-montaje-es-800.webp)](https://silicio.app/ejemplos/led-y-pulsador)

Primer circuito: un LED siempre encendido (con su resistencia de 220 ohm) y otro que se enciende con el pulsador. Enciende la simulación (F5) y mantén apretado el pulsador con el mouse.

Pasa el mouse sobre una pata para ver su voltaje y sobre el LED para ver su corriente.

- 2 resistencias: 220 Ω, 330 Ω
- 2 LED: rojo, verde
- 1 protoboard
- 1 alimentación por USB
- 1 pulsador

### NAND 74HC00 de transistores

[![NAND 74HC00 de transistores](https://silicio.app/img/ej/05-montaje-es-800.webp)](https://silicio.app/ejemplos/nand-74hc00-de-transistores)

Un chip 74HC00 (cuatro compuertas NAND) armado por dentro con transistores CMOS. Los pulsadores van a las entradas 1A y 1B (con resistencias de 10k a GND) y el LED muestra la salida 1Y: se apaga solo cuando aprietas los dos.

Acércate al chip (Ctrl + rueda, o doble clic) para ver sus transistores por dentro.

- 3 resistencias: 2 × 10kΩ, 330 Ω
- 2 pulsadores
- 1 protoboard
- 1 alimentación por USB
- 1 chip: 74HC00
- 1 LED: rojo

### Reloj de 2 Hz con cristal y 74HC4060

[![Reloj de 2 Hz con cristal y 74HC4060](https://silicio.app/img/ej/15-montaje-es-800.webp)](https://silicio.app/ejemplos/reloj-de-2-hz-con-cristal-y-74hc4060)

Un cristal de cuarzo de 32.768 Hz oscila con el inversor sin buffer de un 74HC4060 (patas RS y RTC): 10 MOhm entre ellas, 22 pF de cada pata del cristal a tierra y 330 kOhm entre RTC y el cristal (sin ella el inversor lo ahoga y no arranca, igual que en la vida real).

El contador de 14 etapas divide: Q4 = 2048 Hz y Q14 = 32768 / 16384 = 2 Hz, que hace parpadear el LED. Es el corazón de un reloj digital. Mira las dos señales en el osciloscopio.

- 3 resistencias: 10MΩ, 330kΩ, 330 Ω
- 2 condensadores: 22pF
- 1 protoboard
- 1 alimentación por USB
- 1 chip: 74HC4060
- 1 cristal: 32,768 kHz
- 1 LED: verde
- 1 osciloscopio

### 555 intermitente

[![555 intermitente](https://silicio.app/img/ej/16-montaje-es-800.webp)](https://silicio.app/ejemplos/555-intermitente)

El clásico 555 en modo astable: el condensador de 10 uF se carga por 1k + 10k y se descarga por 10k (pata DIS) entre 1/3 y 2/3 de VCC. f = 1,44 / ((R1 + 2 R2) C) = unos 7 Hz: el LED parpadea.

Cambia el condensador para cambiar la frecuencia. CH1 muestra la salida (pata 3) y CH2 el condensador.

- 3 resistencias: 1kΩ, 10kΩ, 330 Ω
- 1 protoboard
- 1 alimentación por USB
- 1 chip: NE555
- 1 condensador electrolítico: 10µF
- 1 condensador: 10nF
- 1 LED: rojo
- 1 osciloscopio

### Luz nocturna con fotorresistencia y transistor

[![Luz nocturna con fotorresistencia y transistor](https://silicio.app/img/ej/22-montaje-es-800.webp)](https://silicio.app/ejemplos/luz-nocturna-con-fotorresistencia-y-transistor)

Una luz que se enciende sola cuando oscurece, sin chips: la fotorresistencia (LDR) y la resistencia de 22 kΩ forman un divisor.

Con luz la LDR baja a unos cientos de ohm y la base del transistor queda cerca de 0 V: el LED está apagado. En la oscuridad la LDR sube a cientos de kΩ, la base pasa de 0,7 V y el transistor enciende el LED.

Enciende con F5 y gira la rueda del mouse sobre la LDR para bajarle la luz. Pasa el mouse por el LED para ver su corriente.

- 3 resistencias: 22kΩ, 1kΩ, 330 Ω
- 1 fuente de laboratorio
- 1 fotorresistencia
- 1 transistor NPN: 2N2222
- 1 LED: amarillo

### Detector de luz con LM393 y fotorresistencia

[![Detector de luz con LM393 y fotorresistencia](https://silicio.app/img/ej/23-montaje-es-800.webp)](https://silicio.app/ejemplos/detector-de-luz-con-lm393-y-fotorresistencia)

Un comparador decide: el LM393 compara el voltaje de la fotorresistencia (IN+, entre la LDR y 10 kΩ: sube con la luz) con el que eliges en el potenciómetro (IN−).

Si hay menos luz que lo elegido, la salida (colector abierto) baja a 0 V y enciende el LED rojo. Enciende con F5, gira la rueda sobre la LDR para cambiar la luz y arrastra el potenciómetro para cambiar el punto en que salta.

El segundo comparador del chip no se usa: sus entradas van a GND.

- 2 resistencias: 10kΩ, 1kΩ
- 1 fuente de laboratorio
- 1 chip: LM393
- 1 fotorresistencia
- 1 potenciómetro
- 1 LED: rojo

### Compuertas AND y OR con interruptores

[![Compuertas AND y OR con interruptores](https://silicio.app/img/ej/24-montaje-es-800.webp)](https://silicio.app/ejemplos/compuertas-and-y-or-con-interruptores)

La tabla de verdad con tus manos: los dos interruptores (A y B) van a una compuerta AND (74HC08) y a una OR (74HC32). El LED verde muestra A AND B (solo con los dos en 1) y el azul A OR B (con cualquiera en 1).

Enciende con F5 y haz clic en los interruptores. Las entradas que no se usan van a GND: en CMOS una entrada al aire lee cualquier cosa.

- 2 interruptores
- 2 chips: 74HC08, 74HC32
- 2 resistencias: 330 Ω
- 2 LED: verde, azul
- 1 fuente de laboratorio

### Motor con puente H L293D e interruptores

[![Motor con puente H L293D e interruptores](https://silicio.app/img/ej/25-montaje-es-800.webp)](https://silicio.app/ejemplos/motor-con-puente-h-l293d-e-interruptores)

Un puente H cambia el sentido de giro de un motor: con el interruptor A en 1 y el B en 0 el motor gira para un lado; al revés, para el otro; iguales, se detiene. EN12 en 1 habilita la mitad que se usa.

Las cuatro patas GND del medio del L293D también sacan el calor. Enciende con F5, haz clic en los interruptores y mira el motor.

- 2 interruptores
- 1 fuente de laboratorio
- 1 chip: L293D
- 1 motor

### Secuenciador de 10 LEDs con 555 y 74HC4017

[![Secuenciador de 10 LEDs con 555 y 74HC4017](https://silicio.app/img/ej/31-montaje-es-800.webp)](https://silicio.app/ejemplos/secuenciador-de-10-leds-con-555-y-74hc4017)

El clásico de la electrónica: el 555 hace un reloj de unos 4,6 Hz (1 kΩ, 15 kΩ y 10 µF) y el 74HC4017 enciende sus salidas una tras otra, Q0 a Q9, en cada pulso. Las patas Q del 4017 no están en orden: sigue los cables naranjos.

Cada LED lleva su resistencia de 1 kΩ. RST y ENA van a GND para que cuente sin parar. Enciende con F5.

- 12 resistencias: 11 × 1kΩ, 15kΩ
- 10 LED: 5 × amarillo, 5 × rojo
- 2 chips: NE555, 74HC4017
- 1 fuente de laboratorio
- 1 condensador electrolítico: 10µF

### Contador binario 74HC161 con reloj 555

[![Contador binario 74HC161 con reloj 555](https://silicio.app/img/ej/32-montaje-es-800.webp)](https://silicio.app/ejemplos/contador-binario-74hc161-con-reloj-555)

Cuenta en binario de 0 a 15: el 555 da unos 4,6 pulsos por segundo y el 74HC161 suma 1 en cada uno. Los LEDs muestran el número: QA vale 1, QB 2, QC 4 y QD 8.

CLR, LOAD, ENP y ENT van a 5 V (cuenta sin parar) y las entradas de carga A-D a GND. RCO se enciende cuando llega a 15. Enciende con F5.

- 7 resistencias: 6 × 1kΩ, 15kΩ
- 5 LED: 4 × verde, rojo
- 2 chips: NE555, 74HC161
- 1 fuente de laboratorio
- 1 condensador electrolítico: 10µF

### Relé con transistor y diodo

[![Relé con transistor y diodo](https://silicio.app/img/ej/33-montaje-es-800.webp)](https://silicio.app/ejemplos/rele-con-transistor-y-diodo)

Un pin no alcanza a mover un relé (pide unos 70 mA): el transistor NPN hace de interruptor.

Al apretar el pulsador, la base recibe corriente por 1 kΩ, el transistor conduce, la bobina del relé se energiza y el contacto COM pasa de NC (LED rojo) a NO (LED verde). La resistencia de 10 kΩ deja la base en 0 cuando sueltas.

El diodo en paralelo con la bobina absorbe el pico de voltaje al cortarla (sin él, el transistor se puede quemar). Enciende con F5 y mantén apretado el pulsador.

- 4 resistencias: 2 × 330 Ω, 1kΩ, 10kΩ
- 2 LED: rojo, verde
- 1 fuente de laboratorio
- 1 pulsador
- 1 transistor NPN: 2N2222
- 1 relé
- 1 diodo: 1N4007

### Fuente de 5 V con pila de 9 V y regulador 7805

[![Fuente de 5 V con pila de 9 V y regulador 7805](https://silicio.app/img/ej/34-montaje-es-800.webp)](https://silicio.app/ejemplos/fuente-de-5-v-con-pila-de-9-v-y-regulador-7805)

La fuente de casi todo circuito: la pila de 9 V entra al regulador 7805, que entrega 5 V fijos aunque la pila se vaya gastando. Los condensadores de entrada (100 µF) y de salida (10 µF) lo mantienen estable.

El LED verde con su resistencia dice que hay 5 V. Los cables de la pila dan la vuelta por los lados porque su cuerpo está abajo. Enciende con F5 y pasa el mouse por las patas del regulador para ver sus voltajes.

- 2 condensadores electrolíticos: 100µF, 10µF
- 1 pila de 9 V
- 1 regulador de voltaje: 7805
- 1 resistencia: 330 Ω
- 1 LED: verde

### LED RGB mezclando colores con potenciómetros

[![LED RGB mezclando colores con potenciómetros](https://silicio.app/img/ej/35-montaje-es-800.webp)](https://silicio.app/ejemplos/led-rgb-mezclando-colores-con-potenciometros)

Un LED RGB son tres LEDs (rojo, verde y azul) en la misma cápsula, con el cátodo común a GND.

Cada potenciómetro regula la corriente de un color (con 150 Ω en serie para que no se queme al llegar a 0 Ω): mezclando se hace cualquier color, como en una pantalla. Enciende con F5 y arrastra los potenciómetros.

- 3 potenciómetros
- 3 resistencias: 150 Ω
- 1 fuente de laboratorio
- 1 LED RGB

### Alarma de temperatura con termistor y LM358

[![Alarma de temperatura con termistor y LM358](https://silicio.app/img/ej/36-montaje-es-800.webp)](https://silicio.app/ejemplos/alarma-de-temperatura-con-termistor-y-lm358)

El termistor NTC baja su resistencia al calentarse: entre él y 10 kΩ, el voltaje en IN+ sube con la temperatura. El LM358 lo compara con el que eliges en el potenciómetro (IN−, unos 3,25 V, que es como 40 °C).

Si se pasa, su salida sube y suena el zumbador. Enciende con F5 y gira la rueda del mouse sobre el termistor para calentarlo. El segundo amplificador del chip no se usa: sus entradas van a GND.

- 1 fuente de laboratorio
- 1 chip: LM358
- 1 termistor NTC
- 1 resistencia: 10kΩ
- 1 potenciómetro
- 1 buzzer

## Con Arduino y ESP32-C3

Microcontroladores que corren su programa de verdad: pantallas, sensores, motores y semáforos.

### ESP32-C3 parpadeo y botón

[![ESP32-C3 parpadeo y botón](https://silicio.app/img/ej/06-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-parpadeo-y-boton)

El ESP32-C3 corre un programa en C (programas/parpadeo_boton.c): hace parpadear su LED azul (GPIO8) y un LED en la protoboard (GPIO3), y lee el pulsador de GPIO2. Mira la pestaña Terminal: el monitor serie muestra lo que imprime.

Los botones BOOT y RST de la placa también funcionan.

- 2 resistencias: 330 Ω, 10kΩ
- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 LED: rojo
- 1 pulsador

<details><summary>parpadeo_boton.c</summary>

```cpp
/* Parpadeo en tiempo real: LED azul de la placa (GPIO8) y un LED en la protoboard (GPIO3).
 * El botón en GPIO2 (con resistencia a GND) se lee e imprime por el monitor serie. */
#include "sdk.h"

int main(void)
{
    gpio_output(8);
    gpio_output(3);
    gpio_input(2, 0);
    printf("Parpadeo: GPIO8 (LED azul de la placa) y GPIO3 (LED en la protoboard)\n");
    int n = 0;
    for (;;) {
        gpio_set(8, n & 1);          /* el LED azul enciende con 0 */
        gpio_set(3, !(n & 1));
        printf("vuelta %d, boton=%d\n", n, gpio_get(2));
        n++;
        sdk_delay_ms(250);
    }
}
```

</details>

### ESP32-C3 PWM

[![ESP32-C3 PWM](https://silicio.app/img/ej/07-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-pwm)

PWM con el periférico LEDC del ESP32-C3: el LED de GPIO3 sube y baja su brillo. La simulación promedia la corriente del LED en el tiempo, como lo hace tu ojo con un LED real.

- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 resistencia: 220 Ω
- 1 LED: verde

<details><summary>pwm_respira.c</summary>

```cpp
/* LED que "respira": el periférico LEDC genera PWM de 1 kHz en GPIO3 y el programa sube y baja
 * el ciclo de trabajo. Silicio promedia la corriente del LED, así que se ve el brillo intermedio
 * (igual que tu ojo con un LED real). En el monitor serie se ve el ciclo de trabajo. */
#include "sdk.h"

int main(void)
{
    sdk_ledc_timer(0, 8, 312);          /* 2^8 * 312 ciclos de 80 MHz: ~1 kHz */
    sdk_ledc_channel(0, 0, 3, 0);       /* canal 0 -> GPIO3 */
    printf("LED que respira en GPIO3 (PWM de 1 kHz)\n");
    for (;;) {
        for (int d = 0; d <= 256; d += 8) { sdk_ledc_duty(0, d); sdk_delay_ms(30); }
        printf("brillo maximo\n");
        for (int d = 256; d >= 0; d -= 8) { sdk_ledc_duty(0, d); sdk_delay_ms(30); }
        printf("apagado\n");
    }
}
```

</details>

### ESP32-C3 con pantallas OLED y LCD

[![ESP32-C3 con pantallas OLED y LCD](https://silicio.app/img/ej/08-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-con-pantallas-oled-y-lcd)

Dos pantallas en el mismo bus I2C (SDA = GPIO5, SCL = GPIO6): una OLED SSD1306 de 128x64 en la dirección 0x3C y un LCD de 16x2 con su módulo PCF8574 en 0x27.

El programa (programas/pantallas_i2c.c) dibuja texto con una fuente de 5x7 y manda cada cuadro por I2C, bit por bit.

- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 pantalla OLED SSD1306
- 1 pantalla LCD de 16×2 con I²C

<details><summary>pantallas_i2c.c</summary>

```cpp
/* Pantallas por I2C: una OLED SSD1306 (0x3C) y un LCD 16x2 con módulo PCF8574 (0x27).
 * SDA = GPIO5, SCL = GPIO6. Muestra texto, un contador y una barra que se mueve. */
#include "sdk.h"

#define SDA 5
#define SCL 6
#define OLED 0x3C
#define LCD  0x27

static const uint8_t font[95][5] = {
    {0x00,0x00,0x00,0x00,0x00},
    {0x00,0x00,0x5F,0x00,0x00},
    {0x00,0x07,0x00,0x07,0x00},
    {0x14,0x7F,0x14,0x7F,0x14},
    {0x24,0x2A,0x7F,0x2A,0x12},
    {0x23,0x13,0x08,0x64,0x62},
    {0x36,0x49,0x55,0x22,0x50},
    {0x00,0x05,0x03,0x00,0x00},
    {0x00,0x1C,0x22,0x41,0x00},
    {0x00,0x41,0x22,0x1C,0x00},
    {0x08,0x2A,0x1C,0x2A,0x08},
    {0x08,0x08,0x3E,0x08,0x08},
    {0x00,0x50,0x30,0x00,0x00},
    {0x08,0x08,0x08,0x08,0x08},
    {0x00,0x60,0x60,0x00,0x00},
    {0x20,0x10,0x08,0x04,0x02},
    {0x3E,0x51,0x49,0x45,0x3E},
    {0x00,0x42,0x7F,0x40,0x00},
    {0x42,0x61,0x51,0x49,0x46},
    {0x21,0x41,0x45,0x4B,0x31},
    {0x18,0x14,0x12,0x7F,0x10},
    {0x27,0x45,0x45,0x45,0x39},
    {0x3C,0x4A,0x49,0x49,0x30},
    {0x01,0x71,0x09,0x05,0x03},
    {0x36,0x49,0x49,0x49,0x36},
    {0x06,0x49,0x49,0x29,0x1E},
    {0x00,0x36,0x36,0x00,0x00},
    {0x00,0x56,0x36,0x00,0x00},
    {0x08,0x14,0x22,0x41,0x00},
    {0x14,0x14,0x14,0x14,0x14},
    {0x00,0x41,0x22,0x14,0x08},
    {0x02,0x01,0x51,0x09,0x06},
    {0x32,0x49,0x79,0x41,0x3E},
    {0x7E,0x11,0x11,0x11,0x7E},
    {0x7F,0x49,0x49,0x49,0x36},
    {0x3E,0x41,0x41,0x41,0x22},
    {0x7F,0x41,0x41,0x22,0x1C},
    {0x7F,0x49,0x49,0x49,0x41},
    {0x7F,0x09,0x09,0x09,0x01},
    {0x3E,0x41,0x49,0x49,0x7A},
    {0x7F,0x08,0x08,0x08,0x7F},
    {0x00,0x41,0x7F,0x41,0x00},
    {0x20,0x40,0x41,0x3F,0x01},
    {0x7F,0x08,0x14,0x22,0x41},
    {0x7F,0x40,0x40,0x40,0x40},
    {0x7F,0x02,0x0C,0x02,0x7F},
    {0x7F,0x04,0x08,0x10,0x7F},
    {0x3E,0x41,0x41,0x41,0x3E},
    {0x7F,0x09,0x09,0x09,0x06},
    {0x3E,0x41,0x51,0x21,0x5E},
    {0x7F,0x09,0x19,0x29,0x46},
    {0x46,0x49,0x49,0x49,0x31},
    {0x01,0x01,0x7F,0x01,0x01},
    {0x3F,0x40,0x40,0x40,0x3F},
    {0x1F,0x20,0x40,0x20,0x1F},
    {0x3F,0x40,0x38,0x40,0x3F},
    {0x63,0x14,0x08,0x14,0x63},
    {0x07,0x08,0x70,0x08,0x07},
    {0x61,0x51,0x49,0x45,0x43},
    {0x00,0x7F,0x41,0x41,0x00},
    {0x02,0x04,0x08,0x10,0x20},
    {0x00,0x41,0x41,0x7F,0x00},
    {0x04,0x02,0x01,0x02,0x04},
    {0x40,0x40,0x40,0x40,0x40},
    {0x00,0x01,0x02,0x04,0x00},
    {0x20,0x54,0x54,0x54,0x78},
    {0x7F,0x48,0x44,0x44,0x38},
    {0x38,0x44,0x44,0x44,0x20},
    {0x38,0x44,0x44,0x48,0x7F},
    {0x38,0x54,0x54,0x54,0x18},
    {0x08,0x7E,0x09,0x01,0x02},
    {0x0C,0x52,0x52,0x52,0x3E},
    {0x7F,0x08,0x04,0x04,0x78},
    {0x00,0x44,0x7D,0x40,0x00},
    {0x20,0x40,0x44,0x3D,0x00},
    {0x7F,0x10,0x28,0x44,0x00},
    {0x00,0x41,0x7F,0x40,0x00},
    {0x7C,0x04,0x18,0x04,0x78},
    {0x7C,0x08,0x04,0x04,0x78},
    {0x38,0x44,0x44,0x44,0x38},
    {0x7C,0x14,0x14,0x14,0x08},
    {0x08,0x14,0x14,0x18,0x7C},
    {0x7C,0x08,0x04,0x04,0x08},
    {0x48,0x54,0x54,0x54,0x20},
    {0x04,0x3F,0x44,0x40,0x20},
    {0x3C,0x40,0x40,0x20,0x7C},
    {0x1C,0x20,0x40,0x20,0x1C},
    {0x3C,0x40,0x30,0x40,0x3C},
    {0x44,0x28,0x10,0x28,0x44},
    {0x0C,0x50,0x50,0x50,0x3C},
    {0x44,0x64,0x54,0x4C,0x44},
    {0x00,0x08,0x36,0x41,0x00},
    {0x00,0x00,0x7F,0x00,0x00},
    {0x00,0x41,0x36,0x08,0x00},
    {0x08,0x04,0x08,0x10,0x08}
};

/* ---------------- OLED SSD1306 ---------------- */
static uint8_t fb[1024];

static void oled_cmds(const uint8_t *c, int n)
{
    uint8_t buf[17];
    while (n > 0) {
        int k = n > 16 ? 16 : n;
        buf[0] = 0x00;                       /* Co=0, D/C=0: comandos */
        for (int i = 0; i < k; i++) buf[1 + i] = c[i];
        i2c_write(OLED, buf, k + 1);
        c += k; n -= k;
    }
}

static void oled_init(void)
{
    static const uint8_t ini[] = {0xAE, 0xD5, 0x80, 0xA8, 0x3F, 0xD3, 0x00, 0x40, 0x8D, 0x14, 0x20, 0x00,
                                  0xA1, 0xC8, 0xDA, 0x12, 0x81, 0xCF, 0xD9, 0xF1, 0xDB, 0x40, 0xA4, 0xA6, 0xAF};
    oled_cmds(ini, sizeof ini);
}

static void oled_show(void)
{
    static const uint8_t win[] = {0x21, 0, 127, 0x22, 0, 7};
    oled_cmds(win, sizeof win);
    uint8_t buf[17];
    for (int i = 0; i < 1024; i += 16) {
        buf[0] = 0x40;                       /* datos */
        for (int k = 0; k < 16; k++) buf[1 + k] = fb[i + k];
        i2c_write(OLED, buf, 17);
    }
}

static void pset(int x, int y, int on)
{
    if (x < 0 || x > 127 || y < 0 || y > 63) return;
    if (on) fb[(y >> 3) * 128 + x] |= 1 << (y & 7);
    else fb[(y >> 3) * 128 + x] &= ~(1 << (y & 7));
}

static void text(int x, int y, const char *s, int scale)
{
    for (; *s; s++) {
        int c = (unsigned char)*s;
        if (c < 32 || c > 126) c = '?';
        for (int col = 0; col < 5; col++)
            for (int row = 0; row < 7; row++)
                if ((font[c - 32][col] >> row) & 1)
                    for (int a = 0; a < scale; a++)
                        for (int b = 0; b < scale; b++) pset(x + col * scale + a, y + row * scale + b, 1);
        x += 6 * scale;
    }
}

/* ---------------- LCD 16x2 por PCF8574: P0=RS P1=RW P2=E P3=luz P4..P7=D4..D7 ---------------- */
static void lcd_nibble(uint8_t nib, int rs)
{
    uint8_t v = (uint8_t)((nib << 4) | 0x08 | (rs ? 1 : 0));
    uint8_t seq[2] = {(uint8_t)(v | 0x04), v};   /* E=1 y después E=0 */
    i2c_write(LCD, &seq[0], 1);
    i2c_write(LCD, &seq[1], 1);
}

static void lcd_byte(uint8_t b, int rs) { lcd_nibble(b >> 4, rs); lcd_nibble(b & 15, rs); }

static void lcd_init(void)
{
    sdk_delay_ms(50);
    lcd_nibble(0x3, 0); sdk_delay_ms(5);
    lcd_nibble(0x3, 0); sdk_delay_ms(1);
    lcd_nibble(0x3, 0);
    lcd_nibble(0x2, 0);                         /* modo de 4 bits */
    lcd_byte(0x28, 0);                          /* 2 líneas, 5x8 */
    lcd_byte(0x0C, 0);                          /* pantalla encendida, sin cursor */
    lcd_byte(0x06, 0);                          /* avanza a la derecha */
    lcd_byte(0x01, 0); sdk_delay_ms(2);         /* borrar */
}

static void lcd_at(int col, int row, const char *s)
{
    lcd_byte((uint8_t)(0x80 | (row ? 0x40 : 0) | col), 0);
    while (*s) lcd_byte((uint8_t)*s++, 1);
}

int main(void)
{
    i2c_init(SDA, SCL);
    printf("Pantallas: OLED en 0x%02x y LCD en 0x%02x (SDA=GPIO%d, SCL=GPIO%d)\n", OLED, LCD, SDA, SCL);
    oled_init();
    lcd_init();
    lcd_at(0, 0, "Hola, Silicio!");
    char line[24];
    for (int n = 0;; n++) {
        for (int i = 0; i < 1024; i++) fb[i] = 0;
        text(4, 2, "ESP32-C3", 2);
        text(4, 22, "Silicio + OLED", 1);
        sprintf(line, "cuenta: %d", n);
        text(4, 34, line, 1);
        int bx = (n * 6) % 112;
        for (int x = 0; x < 16; x++) for (int y = 50; y < 60; y++) pset(bx + x, y, 1);
        for (int x = 0; x < 128; x++) { pset(x, 47, 1); pset(x, 62, 1); }
        oled_show();
        sprintf(line, "cuenta: %-6d", n);
        lcd_at(0, 1, line);
        printf("cuadro %d\n", n);
        sdk_delay_ms(200);
    }
}
```

</details>

### ESP32-C3 con TM1637, LCD paralelo y matriz MAX7219

[![ESP32-C3 con TM1637, LCD paralelo y matriz MAX7219](https://silicio.app/img/ej/09-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-con-tm1637-lcd-paralelo-y-matriz-max7219)

Tres pantallas manejadas bit por bit desde el programa (programas/modulos_display.c): un display de 4 dígitos TM1637 (2 cables), un LCD 16x2 conectado directo en modo de 4 bits (como la biblioteca LiquidCrystal) y una matriz de 32x8 hecha con 4 MAX7219 en cadena que muestra un texto que se desplaza.

Todo va a 5 V.

- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 display TM1637 de 4 dígitos
- 1 pantalla LCD de 16×2 en paralelo
- 1 matriz de LED MAX7219

<details><summary>modulos_display.c</summary>

```cpp
/* Tres pantallas manejadas "a mano" (bit por bit con GPIO), como lo hacen las bibliotecas de Arduino:
 *  - display de 4 dígitos TM1637:   CLK = GPIO4, DIO = GPIO3 (drenador abierto + pull-up del módulo)
 *  - LCD 16x2 paralelo (4 bits):    RS = GPIO2, E = GPIO1, D4 = GPIO0, D5 = GPIO5, D6 = GPIO6, D7 = GPIO7
 *  - matriz 32x8 (4 x MAX7219):     DIN = GPIO10, CS = GPIO20, CLK = GPIO21
 * Todo a 5 V (riel + de abajo, desde la pata 5V de la placa); las salidas de 3,3 V del C3 alcanzan.
 */
#include "sdk.h"

/* ---------------- utilidades de GPIO ---------------- */
static void pin_out(int p, int v) { gpio_output(p); gpio_set(p, v); }
static void pin_od(int p) {   /* drenador abierto: 1 suelta la línea (sube por el pull-up), 0 la baja */
    gpio_output(p);
    REG_WRITE(GPIO_PIN_REG(p), GPIO_PIN_PAD_DRIVER);
    gpio_set(p, 1);
}

/* ---------------- TM1637 ---------------- */
#define TM_CLK 4
#define TM_DIO 3
static const uint8_t DIG7[10] = {0x3F, 0x06, 0x5B, 0x4F, 0x66, 0x6D, 0x7D, 0x07, 0x7F, 0x6F};
static void tm_delay(void) { sdk_delay_us(3); }
static void tm_start(void) { gpio_set(TM_DIO, 1); gpio_set(TM_CLK, 1); tm_delay(); gpio_set(TM_DIO, 0); tm_delay(); gpio_set(TM_CLK, 0); tm_delay(); }
static void tm_stop(void) { gpio_set(TM_CLK, 0); gpio_set(TM_DIO, 0); tm_delay(); gpio_set(TM_CLK, 1); tm_delay(); gpio_set(TM_DIO, 1); tm_delay(); }
static int tm_byte(uint8_t b)
{
    for (int i = 0; i < 8; i++) {      /* el bit menos significativo primero */
        gpio_set(TM_CLK, 0);
        gpio_set(TM_DIO, (b >> i) & 1);
        tm_delay();
        gpio_set(TM_CLK, 1);
        tm_delay();
    }
    gpio_set(TM_CLK, 0);               /* noveno pulso: el TM1637 responde ACK bajando DIO */
    gpio_set(TM_DIO, 1);
    tm_delay();
    gpio_set(TM_CLK, 1);
    tm_delay();
    int ack = !gpio_get(TM_DIO);
    gpio_set(TM_CLK, 0);
    tm_delay();
    return ack;
}
static int tm_show(const uint8_t seg[4], int brillo)
{
    int ok = 1;
    tm_start(); ok &= tm_byte(0x40); tm_stop();                  /* escribir con autoincremento */
    tm_start(); ok &= tm_byte(0xC0);                             /* desde el dígito 0 */
    for (int k = 0; k < 4; k++) ok &= tm_byte(seg[k]);
    tm_stop();
    tm_start(); ok &= tm_byte((uint8_t)(0x88 | (brillo & 7))); tm_stop();   /* encendido + brillo */
    return ok;
}

/* ---------------- MAX7219 (4 módulos en cadena) ---------------- */
#define MX_DIN 10
#define MX_CS  20
#define MX_CLK 21
#define MX_N   4
static uint8_t fb[8][MX_N];            /* filas x módulos (bit 7 = columna izquierda) */
static void mx_word(uint8_t reg, uint8_t d)
{
    uint16_t w = (uint16_t)((reg << 8) | d);
    for (int i = 15; i >= 0; i--) {
        gpio_set(MX_CLK, 0);
        gpio_set(MX_DIN, (w >> i) & 1);
        gpio_set(MX_CLK, 1);
    }
}
static void mx_all(uint8_t reg, const uint8_t *d)   /* d[m] para cada módulo; el último sale primero */
{
    gpio_set(MX_CS, 0);
    for (int m = MX_N - 1; m >= 0; m--) mx_word(reg, d[m]);
    gpio_set(MX_CS, 1);
}
static void mx_same(uint8_t reg, uint8_t v) { uint8_t d[MX_N]; for (int m = 0; m < MX_N; m++) d[m] = v; mx_all(reg, d); }
static void mx_init(void)
{
    mx_same(0x0F, 0);   /* sin prueba */
    mx_same(0x09, 0);   /* sin decodificar */
    mx_same(0x0B, 7);   /* 8 filas */
    mx_same(0x0A, 4);   /* brillo */
    mx_same(0x0C, 1);   /* encendido */
}
static void mx_flush(void) { for (int r = 0; r < 8; r++) mx_all((uint8_t)(r + 1), fb[r]); }

static const uint8_t FONT[][5] = {   /* 5x7, columnas: espacio, 0-9, A-Z (solo las usadas) */
    {0, 0, 0, 0, 0},
    {0x3E, 0x51, 0x49, 0x45, 0x3E}, {0x00, 0x42, 0x7F, 0x40, 0x00}, {0x42, 0x61, 0x51, 0x49, 0x46}, {0x21, 0x41, 0x45, 0x4B, 0x31},
    {0x18, 0x14, 0x12, 0x7F, 0x10}, {0x27, 0x45, 0x45, 0x45, 0x39}, {0x3C, 0x4A, 0x49, 0x49, 0x30}, {0x01, 0x71, 0x09, 0x05, 0x03},
    {0x36, 0x49, 0x49, 0x49, 0x36}, {0x06, 0x49, 0x49, 0x29, 0x1E},
    {0x7F, 0x08, 0x08, 0x08, 0x7F} /* H */, {0x3E, 0x41, 0x41, 0x41, 0x3E} /* O */, {0x7F, 0x40, 0x40, 0x40, 0x40} /* L */,
    {0x7E, 0x11, 0x11, 0x11, 0x7E} /* A */, {0x46, 0x49, 0x49, 0x49, 0x31} /* S */, {0x00, 0x41, 0x7F, 0x41, 0x00} /* I */,
    {0x3E, 0x41, 0x41, 0x41, 0x22} /* C */, {0x00, 0x36, 0x36, 0x00, 0x00} /* : */
};
static int glyph(char c)
{
    if (c >= '0' && c <= '9') return 1 + c - '0';
    switch (c) { case 'H': return 11; case 'O': return 12; case 'L': return 13; case 'A': return 14; case 'S': return 15;
                 case 'I': return 16; case 'C': return 17; case ':': return 18; default: return 0; }
}
static void mx_text(const char *s, int x0)   /* dibuja texto desde la columna x0 (puede ser negativa) */
{
    for (int r = 0; r < 8; r++) for (int m = 0; m < MX_N; m++) fb[r][m] = 0;
    for (int x = x0; *s; s++, x += 6) {
        const uint8_t *g = FONT[glyph(*s)];
        for (int c = 0; c < 5; c++) {
            int col = x + c;
            if (col < 0 || col >= 8 * MX_N) continue;
            for (int r = 0; r < 7; r++) if ((g[c] >> r) & 1) fb[r][col / 8] |= (uint8_t)(0x80 >> (col % 8));
        }
    }
}

/* ---------------- LCD 16x2 paralelo, 4 bits ---------------- */
#define LCD_RS 2
#define LCD_E  1
static const int LCD_D[4] = {0, 5, 6, 7};      /* D4..D7 */
static void lcd_nib(uint8_t n)
{
    for (int i = 0; i < 4; i++) gpio_set(LCD_D[i], (n >> i) & 1);
    gpio_set(LCD_E, 1); sdk_delay_us(1); gpio_set(LCD_E, 0); sdk_delay_us(50);
}
static void lcd_send(uint8_t b, int rs) { gpio_set(LCD_RS, rs); lcd_nib(b >> 4); lcd_nib(b & 15); }
static void lcd_init(void)
{
    pin_out(LCD_RS, 0); pin_out(LCD_E, 0);
    for (int i = 0; i < 4; i++) pin_out(LCD_D[i], 0);
    sdk_delay_ms(50);
    lcd_nib(3); sdk_delay_ms(5); lcd_nib(3); sdk_delay_us(150); lcd_nib(3); lcd_nib(2);   /* a 4 bits */
    lcd_send(0x28, 0); lcd_send(0x0C, 0); lcd_send(0x01, 0); sdk_delay_ms(2); lcd_send(0x06, 0);
}
static void lcd_at(int col, int row, const char *s) { lcd_send((uint8_t)(0x80 | (row ? 0x40 : 0) | col), 0); while (*s) lcd_send((uint8_t)*s++, 1); }

int main(void)
{
    pin_od(TM_CLK); pin_od(TM_DIO);
    pin_out(MX_DIN, 0); pin_out(MX_CS, 1); pin_out(MX_CLK, 0);
    printf("Modulos: TM1637 (GPIO4/3), LCD paralelo de 4 bits, 4 x MAX7219 (GPIO10/20/21)\n");
    lcd_init();
    lcd_at(0, 0, "Silicio  LCD");
    lcd_at(0, 1, "paralelo 4 bits");
    mx_init();
    int x = 32;
    for (int n = 0;; n++) {
        uint8_t seg[4] = {DIG7[(n / 1000) % 10], (uint8_t)(DIG7[(n / 100) % 10] | ((n & 1) ? 0x80 : 0)), DIG7[(n / 10) % 10], DIG7[n % 10]};
        int ok = tm_show(seg, 7);
        mx_text("HOLA SILICIO", x);
        mx_flush();
        if (--x < -12 * 6) x = 32;
        if (n % 10 == 0) {
            char buf[24];
            sprintf(buf, "n=%-6d tm=%-4s", n, ok ? "ok" : "??");   /* 16 caracteres: tapa lo anterior */
            lcd_at(0, 1, buf);
            printf("vuelta %d (TM1637 %s)\n", n, ok ? "responde ACK" : "sin ACK");
        }
        sdk_delay_ms(60);
    }
}
```

</details>

### ESP32-C3 con reloj, memoria y expansor I2C

[![ESP32-C3 con reloj, memoria y expansor I2C](https://silicio.app/img/ej/17-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-con-reloj-memoria-y-expansor-i2c)

Tres chips en el mismo bus I2C (SDA = GPIO4, SCL = GPIO5): el módulo de reloj DS3231 (0x68), la memoria 24C02 (0x50, con A0-A2 y WP a tierra) y el expansor PCF8574 (0x20).

El programa busca los chips, pone la hora, graba dos bytes en la memoria (y ve que mientras graba no responde), escribe en el expansor y muestra la hora cada segundo en el monitor serie.

Pasa el mouse por los chips para ver su estado.

- 2 chips: 24C02, PCF8574
- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 reloj DS3231

<details><summary>reloj_memoria_expansor.ino</summary>

```cpp
// I2C con tres chips en el mismo bus (SDA = GPIO4, SCL = GPIO5): el reloj DS3231 (0x68), la memoria 24C02 (0x50) y el
// expansor PCF8574 (0x20). Pone la hora, graba y lee la memoria, maneja las patas del expansor y muestra la hora cada segundo.
#include <Wire.h>
uint8_t bcd(uint8_t v) { return (v >> 4) * 10 + (v & 15); }
void setup() {
  Serial.begin(115200);
  Wire.begin(4, 5);
  delay(5);
  for (uint8_t a = 1; a < 127; a++) {
    Wire.beginTransmission(a);
    if (Wire.endTransmission() == 0) Serial.printf("I2C 0x%02X\n", a);
  }
  Wire.beginTransmission(0x68);
  Wire.write(0); Wire.write(0x56); Wire.write(0x34); Wire.write(0x12); Wire.write(3); Wire.write(0x21); Wire.write(0x10); Wire.write(0x26);
  Wire.endTransmission();
  Wire.beginTransmission(0x50); Wire.write(0x10); Wire.write(0xCA); Wire.write(0xFE); Wire.endTransmission();
  Wire.beginTransmission(0x50);
  Serial.printf("EEPROM ocupada: %d\n", Wire.endTransmission() != 0);
  delay(6);
  Wire.beginTransmission(0x50); Wire.write(0x10); Wire.endTransmission(false);
  Wire.requestFrom(0x50, 2);
  uint8_t a = Wire.read(), b = Wire.read();
  Serial.printf("EEPROM %02X %02X\n", a, b);
  Wire.beginTransmission(0x20); Wire.write(0xF0); Wire.endTransmission();
  Wire.requestFrom(0x20, 1);
  Serial.printf("PCF %02X\n", Wire.read());
}
void loop() {
  delay(1000);
  Wire.beginTransmission(0x68); Wire.write(0); Wire.endTransmission(false);
  Wire.requestFrom(0x68, 7);
  uint8_t r[7];
  for (int i = 0; i < 7; i++) r[i] = Wire.read();
  Serial.printf("hora 20%02d-%02d-%02d %02d:%02d:%02d\n", bcd(r[6]), bcd(r[5] & 0x1F), bcd(r[4]), bcd(r[2]), bcd(r[1]), bcd(r[0]));
}
```

</details>

### ESP32-C3 con sensores y servo

[![ESP32-C3 con sensores y servo](https://silicio.app/img/ej/18-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-con-sensores-y-servo)

Sensores leídos sin bibliotecas (programas/sensores): distancia con el HC-SR04 (trabaja a 5 V: su eco baja a 3,3 V con dos resistencias, 1 kOhm en serie y 2 kOhm a tierra, porque una pata del ESP32-C3 no aguanta 5), temperatura y humedad con el DHT22, temperatura por 1-Wire con el DS18B20 (con su resistencia de 4,7 kOhm) y un servo SG90 que va a 45 grados.

Mientras simula, la rueda del mouse sobre un sensor cambia lo que mide (distancia o temperatura); reinicia (F5) para que el programa lo vuelva a leer.

- 3 resistencias: 4.7kΩ, 1kΩ, 2kΩ
- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 sensor de distancia HC-SR04
- 1 sensor de humedad DHT
- 1 termómetro DS18B20
- 1 servo

<details><summary>sensores.ino</summary>

```cpp
// Sensores sin bibliotecas, todo con digitalWrite, digitalRead y micros(): distancia con el HC-SR04 (TRIG = GPIO2,
// ECHO = GPIO3), temperatura y humedad con el DHT22 (GPIO10), temperatura con el DS18B20 por 1-Wire (GPIO1, con 4,7 kOhm
// a 3,3 V) y un servo SG90 (GPIO0) a 45 grados.
#include <Arduino.h>
const int TRIG = 2, ECHO = 3, DHT = 10, OW = 1, SERVO = 0;
bool esperar(int pin, int nivel, unsigned long us) { unsigned long t = micros(); while (digitalRead(pin) != nivel) if (micros() - t > us) return false; return true; }
void owBajo() { pinMode(OW, OUTPUT); digitalWrite(OW, 0); }
void owSuelto() { pinMode(OW, INPUT); }
bool owReset() { owBajo(); delayMicroseconds(480); owSuelto(); delayMicroseconds(70); bool p = digitalRead(OW) == 0; delayMicroseconds(410); return p; }
void owBit(int b) { owBajo(); if (b) { delayMicroseconds(5); owSuelto(); delayMicroseconds(60); } else { delayMicroseconds(60); owSuelto(); delayMicroseconds(5); } }
int owLeerBit() { owBajo(); delayMicroseconds(3); owSuelto(); delayMicroseconds(10); int b = digitalRead(OW); delayMicroseconds(55); return b; }
void owByte(uint8_t v) { for (int i = 0; i < 8; i++) owBit((v >> i) & 1); }
uint8_t owLeer() { uint8_t v = 0; for (int i = 0; i < 8; i++) if (owLeerBit()) v |= 1 << i; return v; }
void setup() {
  Serial.begin(115200);
  pinMode(TRIG, OUTPUT); pinMode(ECHO, INPUT); pinMode(SERVO, OUTPUT); owSuelto();
  delay(50);
  // distancia
  digitalWrite(TRIG, 1); delayMicroseconds(10); digitalWrite(TRIG, 0);
  if (esperar(ECHO, 1, 30000)) { unsigned long t = micros(); esperar(ECHO, 0, 40000); Serial.printf("distancia %lu cm\n", (micros() - t) / 58); }
  else Serial.println("sin eco");
  // DHT22
  pinMode(DHT, OUTPUT); digitalWrite(DHT, 0); delay(2); pinMode(DHT, INPUT);
  uint8_t d[5] = {0};
  bool ok = esperar(DHT, 0, 200) && esperar(DHT, 1, 200) && esperar(DHT, 0, 200);
  for (int k = 0; ok && k < 40; k++) {
    if (!esperar(DHT, 1, 200)) { ok = false; break; }
    unsigned long t = micros();
    if (!esperar(DHT, 0, 200)) { ok = false; break; }
    if (micros() - t > 45) d[k / 8] |= 0x80 >> (k % 8);
  }
  if (ok && (uint8_t)(d[0] + d[1] + d[2] + d[3]) == d[4]) Serial.printf("DHT22 %d.%d C %d.%d %%\n", ((d[2] << 8) | d[3]) / 10, ((d[2] << 8) | d[3]) % 10, ((d[0] << 8) | d[1]) / 10, ((d[0] << 8) | d[1]) % 10);
  else Serial.println("DHT22 error");
  // DS18B20
  Serial.printf("1-Wire presencia %d\n", owReset());
  owByte(0xCC); owByte(0x44);
  int espera = 0; while (!owLeerBit() && espera < 2000) { delay(1); espera++; }
  owReset(); owByte(0xCC); owByte(0xBE);
  uint8_t sp[9]; for (int i = 0; i < 9; i++) sp[i] = owLeer();
  int raw = (int16_t)(sp[1] << 8 | sp[0]);
  Serial.printf("DS18B20 %d.%02d C (conversion %d ms)\n", raw / 16, (raw % 16) * 100 / 16, espera);
  // servo a 45 grados
  for (int k = 0; k < 30; k++) { digitalWrite(SERVO, 1); delayMicroseconds(975); digitalWrite(SERVO, 0); delay(19); }
  Serial.println("servo listo");
}
void loop() { delay(100); }
```

</details>

### Reloj DS3231 con pantalla LCD (ESP32-C3)

[![Reloj DS3231 con pantalla LCD (ESP32-C3)](https://silicio.app/img/ej/20-montaje-es-800.webp)](https://silicio.app/ejemplos/reloj-ds3231-con-pantalla-lcd-esp32-c3)

Cómo se conecta un módulo de reloj: el DS3231 y la pantalla LCD con su placa I2C comparten los mismos dos cables (el bus I2C):

SDA (azul) a GPIO4 y SCL (amarillo) a GPIO5, y cada uno responde a su dirección (0x68 el reloj, 0x27 la pantalla). Los dos se alimentan con 3,3 V (rojo) y GND (negro) del ESP32-C3, que va conectado por USB.

El programa (programas/reloj_lcd) lee la hora cada segundo y la escribe en la pantalla. Enciende con F5. Pasa el mouse por las patas para ver qué es cada una, y con una pieza elegida aprieta F1 para ver su hoja de datos.

- 1 placa ESP32-C3 SuperMini
- 1 reloj DS3231
- 1 pantalla LCD de 16×2 con I²C

<details><summary>reloj_lcd.ino</summary>

```cpp
// Reloj: el módulo DS3231 (0x68) lleva la hora y una pantalla LCD 16x2 con su placa I2C (PCF8574, 0x27) la muestra.
// Los dos van en el mismo bus I2C: SDA = GPIO4 y SCL = GPIO5. El DS3231 parte con la hora del computador.
// La LCD se maneja sin bibliotecas: el PCF8574 tiene P0 = RS, P1 = RW, P2 = E, P3 = luz y P4-P7 = D4-D7 (modo de 4 bits).
#include <Wire.h>

const uint8_t RTC = 0x68, LCD = 0x27;

uint8_t bcd(uint8_t v) { return (v >> 4) * 10 + (v & 15); }

void lcdNibble(uint8_t nib, bool rs) {
  uint8_t b = (nib << 4) | 0x08 | (rs ? 1 : 0);   // luz encendida
  Wire.beginTransmission(LCD); Wire.write(b | 0x04); Wire.endTransmission();   // E arriba
  Wire.beginTransmission(LCD); Wire.write(b); Wire.endTransmission();          // E abajo: la pantalla toma el dato
}
void lcdByte(uint8_t b, bool rs) { lcdNibble(b >> 4, rs); lcdNibble(b & 15, rs); }
void lcdInit() {
  delay(50);
  lcdNibble(0x3, false); delay(5);
  lcdNibble(0x3, false); delay(1);
  lcdNibble(0x3, false);
  lcdNibble(0x2, false);          // modo de 4 bits
  lcdByte(0x28, false);           // 2 líneas, letras de 5x8
  lcdByte(0x0C, false);           // pantalla encendida, sin cursor
  lcdByte(0x06, false);           // avanza a la derecha
  lcdByte(0x01, false); delay(2); // borrar
}
void lcdAt(int col, int row, const char* s) {
  lcdByte(0x80 | (row ? 0x40 : 0) | col, false);
  while (*s) lcdByte(*s++, true);
}

void setup() {
  Serial.begin(115200);
  Wire.begin(4, 5);
  lcdInit();
  lcdAt(0, 0, "Reloj DS3231");
  Serial.println("Reloj DS3231 con LCD I2C");
}

void loop() {
  // lee segundos, minutos, horas, día, fecha, mes y año (en BCD)
  Wire.beginTransmission(RTC); Wire.write(0); Wire.endTransmission(false);
  Wire.requestFrom(RTC, 7);
  uint8_t r[7];
  for (int i = 0; i < 7; i++) r[i] = Wire.read();
  char l1[17], l2[17];
  snprintf(l1, sizeof l1, "    %02d:%02d:%02d    ", bcd(r[2] & 0x3F), bcd(r[1]), bcd(r[0]));
  snprintf(l2, sizeof l2, "   %02d/%02d/20%02d   ", bcd(r[4]), bcd(r[5] & 0x1F), bcd(r[6]));
  lcdAt(0, 0, l1);
  lcdAt(0, 1, l2);
  Serial.printf("%s %s\n", l1, l2);
  delay(1000);
}
```

</details>

### Reloj DS3231 con display de 4 dígitos TM1637 (ESP32-C3)

[![Reloj DS3231 con display de 4 dígitos TM1637 (ESP32-C3)](https://silicio.app/img/ej/21-montaje-es-800.webp)](https://silicio.app/ejemplos/reloj-ds3231-con-display-de-4-digitos-tm1637-esp32-c3)

Un reloj de mesa: el módulo DS3231 lleva la hora (bus I2C: SDA azul a GPIO4, SCL amarillo a GPIO5) y el display TM1637 la muestra como HH:MM con los dos puntos parpadeando (CLK naranjo a GPIO6, DIO verde a GPIO7).

Los cables de 3,3 V y GND dan la vuelta por la izquierda del ESP32-C3 para llegar arriba, donde están las patas de los módulos. El programa (programas/reloj_tm1637) maneja el TM1637 bit por bit, sin bibliotecas. Enciende con F5.

- 1 placa ESP32-C3 SuperMini
- 1 reloj DS3231
- 1 display TM1637 de 4 dígitos

<details><summary>reloj_tm1637.ino</summary>

```cpp
// Reloj de mesa: el módulo DS3231 lleva la hora (I2C: SDA = GPIO4, SCL = GPIO5) y el display TM1637 de 4 dígitos la
// muestra como HH:MM con los dos puntos parpadeando (CLK = GPIO6, DIO = GPIO7). El TM1637 se maneja sin bibliotecas:
// su protocolo se parece al I2C pero sin dirección, y los bits van del menos al más importante.
#include <Wire.h>

const int CLK = 6, DIO = 7;
const uint8_t RTC = 0x68;
const uint8_t DIGITOS[10] = {0x3F, 0x06, 0x5B, 0x4F, 0x66, 0x6D, 0x7D, 0x07, 0x7F, 0x6F};   // segmentos gfedcba

uint8_t bcd(uint8_t v) { return (v >> 4) * 10 + (v & 15); }

// las líneas se sueltan para el 1 (el módulo trae sus pull-up) y se bajan para el 0
void linea(int pin, int v) { if (v) pinMode(pin, INPUT); else { pinMode(pin, OUTPUT); digitalWrite(pin, LOW); } }
void pausa() { delayMicroseconds(5); }
void inicio() { linea(DIO, 1); linea(CLK, 1); pausa(); linea(DIO, 0); pausa(); linea(CLK, 0); pausa(); }
void fin() { linea(CLK, 0); linea(DIO, 0); pausa(); linea(CLK, 1); pausa(); linea(DIO, 1); pausa(); }
void escribir(uint8_t b) {
  for (int i = 0; i < 8; i++) {
    linea(CLK, 0); linea(DIO, (b >> i) & 1); pausa();
    linea(CLK, 1); pausa();
  }
  linea(CLK, 0); linea(DIO, 1); pausa();   // noveno pulso: el TM1637 responde (ACK)
  linea(CLK, 1); pausa();
  linea(CLK, 0); pausa();
}
void mostrar(const uint8_t seg[4], uint8_t brillo) {
  inicio(); escribir(0x40); fin();                       // escribir datos, dirección automática
  inicio(); escribir(0xC0); for (int i = 0; i < 4; i++) escribir(seg[i]); fin();
  inicio(); escribir(0x88 | (brillo & 7)); fin();         // encendido, con su brillo
}

void setup() {
  Serial.begin(115200);
  Wire.begin(4, 5);
  linea(CLK, 1); linea(DIO, 1);
  Serial.println("Reloj DS3231 con display TM1637");
}

void loop() {
  static bool puntos = false;
  Wire.beginTransmission(RTC); Wire.write(0); Wire.endTransmission(false);
  Wire.requestFrom(RTC, 3);
  uint8_t s = Wire.read(), m = Wire.read(), h = Wire.read() & 0x3F;
  const int hh = bcd(h), mm = bcd(m);
  uint8_t seg[4] = {DIGITOS[hh / 10], DIGITOS[hh % 10], DIGITOS[mm / 10], DIGITOS[mm % 10]};
  puntos = !puntos;
  if (puntos) seg[1] |= 0x80;                             // los dos puntos van en el segundo dígito
  mostrar(seg, 4);
  Serial.printf("%02d:%02d:%02d\n", hh, mm, bcd(s));
  delay(500);
}
```

</details>

### Semáforo con ESP32-C3 y botón para peatones

[![Semáforo con ESP32-C3 y botón para peatones](https://silicio.app/img/ej/26-montaje-es-800.webp)](https://silicio.app/ejemplos/semaforo-con-esp32-c3-y-boton-para-peatones)

Cinco LEDs con su resistencia (GPIO0 a GPIO4: verde, amarillo y rojo para los autos; verde y rojo para los peatones) y un pulsador en GPIO5 que pide el paso (usa el pull-up de adentro del ESP32-C3: suelto lee 1, apretado 0).

Enciende con F5 y mantén apretado el pulsador con el mouse. El programa está en programas/semaforo.

- 5 resistencias: 220 Ω
- 5 LED: 2 × verde, 2 × rojo, amarillo
- 1 placa ESP32-C3 SuperMini
- 1 pulsador

<details><summary>semaforo.ino</summary>

```cpp
// Semáforo con botón para peatones: verde, amarillo y rojo para los autos (GPIO0, GPIO1, GPIO2) y verde y rojo para
// los peatones (GPIO3, GPIO4). El botón (GPIO5 a GND, con el pull-up de adentro) pide el paso.
const int AUTO_VERDE = 0, AUTO_AMARILLO = 1, AUTO_ROJO = 2, PEATON_VERDE = 3, PEATON_ROJO = 4, BOTON = 5;

void luces(int av, int aa, int ar, int pv, int pr) {
  digitalWrite(AUTO_VERDE, av); digitalWrite(AUTO_AMARILLO, aa); digitalWrite(AUTO_ROJO, ar);
  digitalWrite(PEATON_VERDE, pv); digitalWrite(PEATON_ROJO, pr);
}

void setup() {
  Serial.begin(115200);
  for (int p = 0; p <= 4; p++) pinMode(p, OUTPUT);
  pinMode(BOTON, INPUT_PULLUP);
  luces(1, 0, 0, 0, 1);
  Serial.println("Semaforo: aprieta el boton para cruzar");
}

void loop() {
  // verde para los autos hasta que alguien aprieta el botón (o pasan 8 segundos)
  unsigned long t0 = millis();
  while (digitalRead(BOTON) == HIGH && millis() - t0 < 8000) delay(20);
  Serial.println(digitalRead(BOTON) == LOW ? "Pidieron cruzar" : "Cambio por tiempo");
  luces(0, 1, 0, 0, 1); delay(1500);                     // amarillo
  luces(0, 0, 1, 1, 0); delay(4000);                     // rojo para autos, verde para peatones
  for (int i = 0; i < 4; i++) { luces(0, 0, 1, 0, 0); delay(250); luces(0, 0, 1, 1, 0); delay(250); }   // verde que parpadea
  luces(1, 0, 0, 0, 1);
}
```

</details>

### 8 LEDs con 74HC595 y ESP32-C3 (SPI)

[![8 LEDs con 74HC595 y ESP32-C3 (SPI)](https://silicio.app/img/ej/27-montaje-es-800.webp)](https://silicio.app/ejemplos/8-leds-con-74hc595-y-esp32-c3-spi)

Ocho salidas con tres cables: el ESP32-C3 manda un byte por SPI (MOSI = GPIO7 al dato SER, SCK = GPIO6 al reloj SRCLK) y CS0 (GPIO10) sube al final de cada byte: en RCLK, copia los 8 bits a las salidas QA-QH. Una luz va y vuelve.

OE va a GND (salidas encendidas) y SRCLR a 3,3 V (sin borrar). El programa está en programas/spi_barra.

- 8 resistencias: 330 Ω
- 8 LED: amarillo
- 1 placa ESP32-C3 SuperMini
- 1 chip: 74HC595

<details><summary>spi_barra.ino</summary>

```cpp
// SPI: manda bytes al 74HC595 de la placa, que los muestra en la barra de 8 LEDs amarillos.
#include <SPI.h>

void setup() {
  Serial.begin(115200);
  SPI.begin();
  Serial.println("SPI -> 74HC595: luz que va y vuelve");
}

void loop() {
  for (int i = 0; i < 8; i++) {
    SPI.transfer(1 << i);
    delay(150);
  }
  for (int i = 6; i > 0; i--) {
    SPI.transfer(1 << i);
    delay(150);
  }
}
```

</details>

### Motor paso a paso con ULN2003 y ESP32-C3

[![Motor paso a paso con ULN2003 y ESP32-C3](https://silicio.app/img/ej/37-montaje-es-800.webp)](https://silicio.app/ejemplos/motor-paso-a-paso-con-uln2003-y-esp32-c3)

Un motor que avanza de a pasos exactos: el ESP32-C3 activa sus cuatro bobinas en orden (GPIO0 a GPIO3) a través del ULN2003, que entrega la corriente que un pin no puede.

Las salidas van a los cables azul, rosa, amarillo y naranjo del 28BYJ-48 y su cable rojo (el común) va a 5 V, igual que COM del ULN2003 (sus diodos de protección). Las entradas 5B a 7B, que no se usan, van a GND.

Da un cuarto de vuelta para cada lado. Enciende con F5.

- 1 placa ESP32-C3 SuperMini
- 1 chip: ULN2003
- 1 motor paso a paso

<details><summary>paso_a_paso.ino</summary>

```cpp
// Motor paso a paso 28BYJ-48 con su driver ULN2003: el ESP32-C3 activa las cuatro bobinas en orden (GPIO0 a GPIO3 ->
// IN1 a IN4 del ULN2003 -> azul, rosa, amarillo y naranjo). Con su reducción, 2048 pasos son una vuelta completa.
// Da un cuarto de vuelta para un lado, espera y vuelve.
const int BOBINA[4] = {0, 1, 2, 3};
const uint8_t SECUENCIA[4] = {0b0011, 0b0110, 0b1100, 0b1001};   // paso completo: dos bobinas a la vez (más fuerza)

int paso = 0;
void avanzar(int dir) {
  paso = (paso + dir + 4) % 4;
  for (int i = 0; i < 4; i++) digitalWrite(BOBINA[i], (SECUENCIA[paso] >> i) & 1);
  delay(3);                                     // más rápido que esto, el motor pierde pasos
}

void setup() {
  Serial.begin(115200);
  for (int i = 0; i < 4; i++) pinMode(BOBINA[i], OUTPUT);
  Serial.println("Motor paso a paso: 512 pasos = un cuarto de vuelta");
}

void loop() {
  Serial.println("Para un lado");
  for (int i = 0; i < 512; i++) avanzar(+1);
  delay(500);
  Serial.println("Para el otro");
  for (int i = 0; i < 512; i++) avanzar(-1);
  delay(500);
}
```

</details>

### Arduino Uno con LED y pulsador

[![Arduino Uno con LED y pulsador](https://silicio.app/img/ej/38-montaje-es-800.webp)](https://silicio.app/ejemplos/arduino-uno-con-led-y-pulsador)

El primer circuito con un Arduino Uno: el LED L de la placa (pin 13) parpadea solo, y el LED rojo del pin 8 se enciende mientras aprietas el pulsador del pin 2.

El pulsador va a GND y el programa usa el pull-up de adentro del ATmega328P (INPUT_PULLUP): suelto lee HIGH y apretado LOW. El Arduino va conectado por USB, que le da los 5 V.

Enciende con F5 y mantén apretado el pulsador con el mouse; el monitor serie (panel Terminal) dice cuándo lo aprietas. El programa está en programas/led_pulsador: ábrelo, cámbialo y aprieta F9 para cargarlo.

- 1 Arduino Uno
- 1 resistencia: 220 Ω
- 1 LED: rojo
- 1 pulsador

<details><summary>led_pulsador.ino</summary>

```cpp
// Arduino Uno: el LED L de la placa (pin 13) parpadea solo y el LED del pin 8 se enciende mientras
// aprietas el pulsador del pin 2 (usa el pull-up de adentro: suelto lee HIGH, apretado LOW).
const int LED = 8;
const int BOTON = 2;

void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);
  pinMode(LED, OUTPUT);
  pinMode(BOTON, INPUT_PULLUP);
  Serial.println("Arduino Uno listo: aprieta el pulsador");
}

unsigned long antes = 0;
bool encendido = false;
int estadoAnterior = HIGH;

void loop() {
  // parpadeo sin delay(): cada 500 ms cambia el LED de la placa
  if (millis() - antes >= 500) {
    antes = millis();
    encendido = !encendido;
    digitalWrite(LED_BUILTIN, encendido ? HIGH : LOW);
  }
  // el pulsador enciende el LED del pin 8
  int estado = digitalRead(BOTON);
  digitalWrite(LED, estado == LOW ? HIGH : LOW);
  if (estado != estadoAnterior) {
    Serial.println(estado == LOW ? "apretado" : "suelto");
    estadoAnterior = estado;
    delay(20);   // espera a que el contacto deje de rebotar
  }
}
```

</details>

### Arduino Uno con potenciómetro y LED (PWM)

[![Arduino Uno con potenciómetro y LED (PWM)](https://silicio.app/img/ej/39-montaje-es-800.webp)](https://silicio.app/ejemplos/arduino-uno-con-potenciometro-y-led-pwm)

El potenciómetro es un divisor entre 5 V y GND: su pata del medio (W) va a la entrada analógica A0, que lee de 0 a 1023.

El programa (programas/brillo_pot) convierte esa lectura en el brillo del LED del pin 9 con PWM (analogWrite de 0 a 255): el pin prende y apaga 490 veces por segundo y el LED brilla según el tiempo encendido.

Enciende con F5 y gira la rueda del mouse sobre el potenciómetro. El monitor serie muestra los valores.

- 1 Arduino Uno
- 1 resistencia: 220 Ω
- 1 LED: verde
- 1 potenciómetro

<details><summary>brillo_pot.ino</summary>

```cpp
// Arduino Uno: el potenciómetro (en A0) fija el brillo del LED del pin 9 con PWM (analogWrite).
const int LED = 9;   // los pines con ~ tienen PWM: 3, 5, 6, 9, 10 y 11

void setup() {
  Serial.begin(9600);
  pinMode(LED, OUTPUT);
}

unsigned long antes = 0;

void loop() {
  int valor = analogRead(A0);               // 0 a 1023 (0 a 5 V)
  int brillo = map(valor, 0, 1023, 0, 255);
  analogWrite(LED, brillo);                 // 0 (apagado) a 255 (máximo)
  if (millis() - antes >= 250) {
    antes = millis();
    Serial.print("A0 = ");
    Serial.print(valor);
    Serial.print("   brillo = ");
    Serial.println(brillo);
  }
}
```

</details>

### Arduino Uno termómetro con NTC y pantalla LCD I2C

[![Arduino Uno termómetro con NTC y pantalla LCD I2C](https://silicio.app/img/ej/40-montaje-es-800.webp)](https://silicio.app/ejemplos/arduino-uno-termometro-con-ntc-y-pantalla-lcd-i2c)

Un termómetro de verdad: el termistor NTC (10 kΩ a 25 °C) y una resistencia de 10 kΩ forman un divisor desde los 5 V del Arduino; el punto del medio va a A0.

El programa (programas/termometro_lcd) calcula la resistencia del NTC, la convierte en temperatura con la ecuación Beta y la escribe en la pantalla LCD 16x2, que va por I2C (SDA azul a A4, SCL amarillo a A5, dirección 0x27) con la biblioteca LiquidCrystal_I2C.

Enciende con F5 y gira la rueda del mouse sobre el NTC para calentarlo o enfriarlo.

- 1 Arduino Uno
- 1 resistencia: 10kΩ
- 1 termistor NTC
- 1 pantalla LCD de 16×2 con I²C

<details><summary>termometro_lcd.ino</summary>

```cpp
// Arduino Uno: termómetro con un termistor NTC de 10 kΩ y una pantalla LCD 16x2 con placa I2C (0x27).
// El NTC y una resistencia de 10 kΩ forman un divisor en A0; la pantalla va por I2C (A4 = SDA, A5 = SCL).
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <math.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Termometro NTC");
}

void loop() {
  int valor = analogRead(A0);
  float r = 10000.0 * valor / (1023.0 - valor);                      // resistencia del NTC
  float t = 1.0 / (log(r / 10000.0) / 3950.0 + 1.0 / 298.15) - 273.15;   // ecuación Beta (B = 3950)
  lcd.setCursor(0, 1);
  lcd.print(t, 1);
  lcd.print(" C          ");
  Serial.print("Temperatura: ");
  Serial.print(t, 1);
  Serial.println(" C");
  delay(500);
}
```

</details>

## Instrumentos y reparación

Para practicar con el osciloscopio, el analizador lógico y placas con una falla que hay que encontrar.

### Generador, filtro RC y osciloscopio

[![Generador, filtro RC y osciloscopio](https://silicio.app/img/ej/10-montaje-es-800.webp)](https://silicio.app/ejemplos/generador-filtro-rc-y-osciloscopio)

Un generador de funciones entrega una onda cuadrada de 1 kHz (0 a 5 V) a un filtro RC (1 kΩ y 100 nF: tau = 0,1 ms).

El osciloscopio muestra la entrada (CH1, amarillo) y la carga y descarga del condensador (CH2, celeste); el multimetro mide el promedio en el condensador.

Prueba cambiar la forma de onda y la frecuencia del generador mientras corre, y activa la FFT en el osciloscopio.

- 1 protoboard
- 1 resistencia: 1kΩ
- 1 condensador: 100nF
- 1 generador de señales
- 1 osciloscopio
- 1 multímetro

### Fuente con límite de corriente

[![Fuente con límite de corriente](https://silicio.app/img/ej/11-montaje-es-800.webp)](https://silicio.app/ejemplos/fuente-con-limite-de-corriente)

Un LED SIN resistencia conectado a una fuente de laboratorio de 5 V con el límite de corriente en 20 mA. La fuente entra en modo CC (luz roja): baja el voltaje para que no pasen más de 20 mA y el LED se salva.

El multímetro, en serie y en modo A DC, mide la corriente. Sube el límite en el panel de la fuente y mira cómo sube la corriente (sin límite, un LED así se quemaría).

- 1 protoboard
- 1 fuente de laboratorio
- 1 multímetro
- 1 LED: rojo

### ESP32-C3 y analizador lógico I2C

[![ESP32-C3 y analizador lógico I2C](https://silicio.app/img/ej/12-montaje-es-800.webp)](https://silicio.app/ejemplos/esp32-c3-y-analizador-logico-i2c)

El mismo programa de las pantallas por I2C, ahora espiado con un analizador lógico: D0 en SCL (GPIO6) y D1 en SDA (GPIO5).

En su panel se ven los bits y los mensajes decodificados: la dirección de la OLED (0x3C) y del LCD (0x27), los ACK y cada byte. Pausa la captura y recórrela con el mouse.

- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 pantalla OLED SSD1306
- 1 pantalla LCD de 16×2 con I²C
- 1 analizador lógico

<details><summary>pantallas_i2c.c</summary>

```cpp
/* Pantallas por I2C: una OLED SSD1306 (0x3C) y un LCD 16x2 con módulo PCF8574 (0x27).
 * SDA = GPIO5, SCL = GPIO6. Muestra texto, un contador y una barra que se mueve. */
#include "sdk.h"

#define SDA 5
#define SCL 6
#define OLED 0x3C
#define LCD  0x27

static const uint8_t font[95][5] = {
    {0x00,0x00,0x00,0x00,0x00},
    {0x00,0x00,0x5F,0x00,0x00},
    {0x00,0x07,0x00,0x07,0x00},
    {0x14,0x7F,0x14,0x7F,0x14},
    {0x24,0x2A,0x7F,0x2A,0x12},
    {0x23,0x13,0x08,0x64,0x62},
    {0x36,0x49,0x55,0x22,0x50},
    {0x00,0x05,0x03,0x00,0x00},
    {0x00,0x1C,0x22,0x41,0x00},
    {0x00,0x41,0x22,0x1C,0x00},
    {0x08,0x2A,0x1C,0x2A,0x08},
    {0x08,0x08,0x3E,0x08,0x08},
    {0x00,0x50,0x30,0x00,0x00},
    {0x08,0x08,0x08,0x08,0x08},
    {0x00,0x60,0x60,0x00,0x00},
    {0x20,0x10,0x08,0x04,0x02},
    {0x3E,0x51,0x49,0x45,0x3E},
    {0x00,0x42,0x7F,0x40,0x00},
    {0x42,0x61,0x51,0x49,0x46},
    {0x21,0x41,0x45,0x4B,0x31},
    {0x18,0x14,0x12,0x7F,0x10},
    {0x27,0x45,0x45,0x45,0x39},
    {0x3C,0x4A,0x49,0x49,0x30},
    {0x01,0x71,0x09,0x05,0x03},
    {0x36,0x49,0x49,0x49,0x36},
    {0x06,0x49,0x49,0x29,0x1E},
    {0x00,0x36,0x36,0x00,0x00},
    {0x00,0x56,0x36,0x00,0x00},
    {0x08,0x14,0x22,0x41,0x00},
    {0x14,0x14,0x14,0x14,0x14},
    {0x00,0x41,0x22,0x14,0x08},
    {0x02,0x01,0x51,0x09,0x06},
    {0x32,0x49,0x79,0x41,0x3E},
    {0x7E,0x11,0x11,0x11,0x7E},
    {0x7F,0x49,0x49,0x49,0x36},
    {0x3E,0x41,0x41,0x41,0x22},
    {0x7F,0x41,0x41,0x22,0x1C},
    {0x7F,0x49,0x49,0x49,0x41},
    {0x7F,0x09,0x09,0x09,0x01},
    {0x3E,0x41,0x49,0x49,0x7A},
    {0x7F,0x08,0x08,0x08,0x7F},
    {0x00,0x41,0x7F,0x41,0x00},
    {0x20,0x40,0x41,0x3F,0x01},
    {0x7F,0x08,0x14,0x22,0x41},
    {0x7F,0x40,0x40,0x40,0x40},
    {0x7F,0x02,0x0C,0x02,0x7F},
    {0x7F,0x04,0x08,0x10,0x7F},
    {0x3E,0x41,0x41,0x41,0x3E},
    {0x7F,0x09,0x09,0x09,0x06},
    {0x3E,0x41,0x51,0x21,0x5E},
    {0x7F,0x09,0x19,0x29,0x46},
    {0x46,0x49,0x49,0x49,0x31},
    {0x01,0x01,0x7F,0x01,0x01},
    {0x3F,0x40,0x40,0x40,0x3F},
    {0x1F,0x20,0x40,0x20,0x1F},
    {0x3F,0x40,0x38,0x40,0x3F},
    {0x63,0x14,0x08,0x14,0x63},
    {0x07,0x08,0x70,0x08,0x07},
    {0x61,0x51,0x49,0x45,0x43},
    {0x00,0x7F,0x41,0x41,0x00},
    {0x02,0x04,0x08,0x10,0x20},
    {0x00,0x41,0x41,0x7F,0x00},
    {0x04,0x02,0x01,0x02,0x04},
    {0x40,0x40,0x40,0x40,0x40},
    {0x00,0x01,0x02,0x04,0x00},
    {0x20,0x54,0x54,0x54,0x78},
    {0x7F,0x48,0x44,0x44,0x38},
    {0x38,0x44,0x44,0x44,0x20},
    {0x38,0x44,0x44,0x48,0x7F},
    {0x38,0x54,0x54,0x54,0x18},
    {0x08,0x7E,0x09,0x01,0x02},
    {0x0C,0x52,0x52,0x52,0x3E},
    {0x7F,0x08,0x04,0x04,0x78},
    {0x00,0x44,0x7D,0x40,0x00},
    {0x20,0x40,0x44,0x3D,0x00},
    {0x7F,0x10,0x28,0x44,0x00},
    {0x00,0x41,0x7F,0x40,0x00},
    {0x7C,0x04,0x18,0x04,0x78},
    {0x7C,0x08,0x04,0x04,0x78},
    {0x38,0x44,0x44,0x44,0x38},
    {0x7C,0x14,0x14,0x14,0x08},
    {0x08,0x14,0x14,0x18,0x7C},
    {0x7C,0x08,0x04,0x04,0x08},
    {0x48,0x54,0x54,0x54,0x20},
    {0x04,0x3F,0x44,0x40,0x20},
    {0x3C,0x40,0x40,0x20,0x7C},
    {0x1C,0x20,0x40,0x20,0x1C},
    {0x3C,0x40,0x30,0x40,0x3C},
    {0x44,0x28,0x10,0x28,0x44},
    {0x0C,0x50,0x50,0x50,0x3C},
    {0x44,0x64,0x54,0x4C,0x44},
    {0x00,0x08,0x36,0x41,0x00},
    {0x00,0x00,0x7F,0x00,0x00},
    {0x00,0x41,0x36,0x08,0x00},
    {0x08,0x04,0x08,0x10,0x08}
};

/* ---------------- OLED SSD1306 ---------------- */
static uint8_t fb[1024];

static void oled_cmds(const uint8_t *c, int n)
{
    uint8_t buf[17];
    while (n > 0) {
        int k = n > 16 ? 16 : n;
        buf[0] = 0x00;                       /* Co=0, D/C=0: comandos */
        for (int i = 0; i < k; i++) buf[1 + i] = c[i];
        i2c_write(OLED, buf, k + 1);
        c += k; n -= k;
    }
}

static void oled_init(void)
{
    static const uint8_t ini[] = {0xAE, 0xD5, 0x80, 0xA8, 0x3F, 0xD3, 0x00, 0x40, 0x8D, 0x14, 0x20, 0x00,
                                  0xA1, 0xC8, 0xDA, 0x12, 0x81, 0xCF, 0xD9, 0xF1, 0xDB, 0x40, 0xA4, 0xA6, 0xAF};
    oled_cmds(ini, sizeof ini);
}

static void oled_show(void)
{
    static const uint8_t win[] = {0x21, 0, 127, 0x22, 0, 7};
    oled_cmds(win, sizeof win);
    uint8_t buf[17];
    for (int i = 0; i < 1024; i += 16) {
        buf[0] = 0x40;                       /* datos */
        for (int k = 0; k < 16; k++) buf[1 + k] = fb[i + k];
        i2c_write(OLED, buf, 17);
    }
}

static void pset(int x, int y, int on)
{
    if (x < 0 || x > 127 || y < 0 || y > 63) return;
    if (on) fb[(y >> 3) * 128 + x] |= 1 << (y & 7);
    else fb[(y >> 3) * 128 + x] &= ~(1 << (y & 7));
}

static void text(int x, int y, const char *s, int scale)
{
    for (; *s; s++) {
        int c = (unsigned char)*s;
        if (c < 32 || c > 126) c = '?';
        for (int col = 0; col < 5; col++)
            for (int row = 0; row < 7; row++)
                if ((font[c - 32][col] >> row) & 1)
                    for (int a = 0; a < scale; a++)
                        for (int b = 0; b < scale; b++) pset(x + col * scale + a, y + row * scale + b, 1);
        x += 6 * scale;
    }
}

/* ---------------- LCD 16x2 por PCF8574: P0=RS P1=RW P2=E P3=luz P4..P7=D4..D7 ---------------- */
static void lcd_nibble(uint8_t nib, int rs)
{
    uint8_t v = (uint8_t)((nib << 4) | 0x08 | (rs ? 1 : 0));
    uint8_t seq[2] = {(uint8_t)(v | 0x04), v};   /* E=1 y después E=0 */
    i2c_write(LCD, &seq[0], 1);
    i2c_write(LCD, &seq[1], 1);
}

static void lcd_byte(uint8_t b, int rs) { lcd_nibble(b >> 4, rs); lcd_nibble(b & 15, rs); }

static void lcd_init(void)
{
    sdk_delay_ms(50);
    lcd_nibble(0x3, 0); sdk_delay_ms(5);
    lcd_nibble(0x3, 0); sdk_delay_ms(1);
    lcd_nibble(0x3, 0);
    lcd_nibble(0x2, 0);                         /* modo de 4 bits */
    lcd_byte(0x28, 0);                          /* 2 líneas, 5x8 */
    lcd_byte(0x0C, 0);                          /* pantalla encendida, sin cursor */
    lcd_byte(0x06, 0);                          /* avanza a la derecha */
    lcd_byte(0x01, 0); sdk_delay_ms(2);         /* borrar */
}

static void lcd_at(int col, int row, const char *s)
{
    lcd_byte((uint8_t)(0x80 | (row ? 0x40 : 0) | col), 0);
    while (*s) lcd_byte((uint8_t)*s++, 1);
}

int main(void)
{
    i2c_init(SDA, SCL);
    printf("Pantallas: OLED en 0x%02x y LCD en 0x%02x (SDA=GPIO%d, SCL=GPIO%d)\n", OLED, LCD, SDA, SCL);
    oled_init();
    lcd_init();
    lcd_at(0, 0, "Hola, Silicio!");
    char line[24];
    for (int n = 0;; n++) {
        for (int i = 0; i < 1024; i++) fb[i] = 0;
        text(4, 2, "ESP32-C3", 2);
        text(4, 22, "Silicio + OLED", 1);
        sprintf(line, "cuenta: %d", n);
        text(4, 34, line, 1);
        int bx = (n * 6) % 112;
        for (int x = 0; x < 16; x++) for (int y = 50; y < 60; y++) pset(bx + x, y, 1);
        for (int x = 0; x < 128; x++) { pset(x, 47, 1); pset(x, 62, 1); }
        oled_show();
        sprintf(line, "cuenta: %-6d", n);
        lcd_at(0, 1, line);
        printf("cuadro %d\n", n);
        sdk_delay_ms(200);
    }
}
```

</details>

### Grabar un MP2884A con un ESP32-C3

[![Grabar un MP2884A con un ESP32-C3](https://silicio.app/img/ej/14-montaje-es-800.webp)](https://silicio.app/ejemplos/grabar-un-mp2884a-con-un-esp32-c3)

Un MP2884A nuevo (el controlador digital que alimenta la GPU de un notebook) viene con la EEPROM en blanco: responde por PMBus pero no entrega energía hasta que se le graba su configuración.

Aquí un ESP32-C3 hace de programador (programas/programador_mp2884a: el mismo sketch de Arduino sirve en un ESP32-C3 de verdad).

Enciende la simulación (F5), abre la pestaña Terminal y escribe 1 y Enter: escribe los registros, los lee de vuelta y los guarda en la EEPROM (200 ms).

Después apaga y prende el chip con el interruptor de VDD33 y escribe v para verificar lo que quedó guardado. La dirección (0x26) la fija el divisor de ADDR: 3,32k desde VDD18 y 430 ohm a tierra, como en la placa del notebook.

La configuración de este ejemplo es inventada (configuraciones/MP2884A_ejemplo.txt); para una placa real se usa el .txt de MPS de ese chip.

- 4 resistencias: 2 × 4.7kΩ, 3.32kΩ, 430 Ω
- 1 protoboard
- 1 placa ESP32-C3 SuperMini
- 1 controlador MP2884A
- 1 interruptor

<details><summary>programador_mp2884a.ino</summary>

```cpp
// Programador del MP2884A (MPS) con un ESP32-C3: graba la configuración (el "firmware") en un chip nuevo, la
// verifica leyéndola de vuelta y la guarda en su EEPROM. Corre igual en Silicio y en un ESP32-C3 de verdad
// (Arduino IDE con el core de ESP32). La configuración está en configuracion.h (Silicio la genera desde los
// archivos .txt del programa de MPS: tools/repara/mps_a_arduino.py).
//
// Conexiones (chip en una placa adaptadora o zócalo QFN-40, o soldado en su placa con ella desconectada):
//   GPIO4 -> SDA (pata 34) y GPIO5 -> SCL (pata 35), cada una con 4,7 kΩ a 3,3 V
//   3V3   -> VDD33 (pata 12), con 1 µF a tierra          GND -> AGND (almohadilla de abajo), T4 (27) y T5 (30)
//   VDD18 (23): 1 µF a tierra · IREF (26): 61,9 kΩ a tierra · EN (36): a tierra (la salida queda apagada)
//   ADDR (24): a tierra (dirección 0x20) o el divisor de su placa: 3,32 kΩ desde VDD18 y 110 Ω (0x22) o 430 Ω (0x26)
// Abre el monitor serie a 115200: busca el chip, muestra lo que tiene y pregunta qué grabar.
#include <Wire.h>
#include "configuracion.h"

const int PIN_SDA = 4, PIN_SCL = 5;
const uint8_t STORE_USER_ALL = 0x15, WRITE_PROTECT = 0x13, MFR_USER_PWD = 0x04, CONFIG_ID = 0x46, MFR_PMBUS_ADDR = 0xBE;
const uint8_t STATUS_WORD = 0x79, STATUS_CML = 0x7E;
uint8_t chip = 0;   // dirección donde respondió

// ------------------------------------------------------------------ PMBus
bool escribir(uint8_t dir, uint8_t cmd, uint16_t v, int bytes) {
  Wire.beginTransmission(dir);
  Wire.write(cmd);
  Wire.write((uint8_t)(v & 0xFF));
  if (bytes > 1) Wire.write((uint8_t)(v >> 8));
  return Wire.endTransmission() == 0;
}

bool enviar(uint8_t dir, uint8_t cmd) {
  Wire.beginTransmission(dir);
  Wire.write(cmd);
  return Wire.endTransmission() == 0;
}

bool leer(uint8_t dir, uint8_t cmd, int bytes, uint16_t &v) {
  Wire.beginTransmission(dir);
  Wire.write(cmd);
  if (Wire.endTransmission(false) != 0) return false;
  if ((int)Wire.requestFrom((int)dir, bytes) != bytes) return false;
  v = (uint16_t)Wire.read();
  if (bytes > 1) v |= (uint16_t)((uint16_t)Wire.read() << 8);
  return true;
}

bool responde(uint8_t dir) {
  Wire.beginTransmission(dir);
  return Wire.endTransmission() == 0;
}

// MFR_PMBUS_ADDR con el bit 7 en 0: los 4 bits de abajo los pone la pata ADDR, no se comparan
bool igual(const RegMps &r, uint16_t v) {
  if (r.cmd == MFR_PMBUS_ADDR && !(r.valor & 0x80)) return (v & 0xF0) == (r.valor & 0xF0);
  return v == r.valor;
}

// ------------------------------------------------------------------ teclado (monitor serie)
char tecla() {
  for (;;) {
    while (!Serial.available()) delay(10);
    char c = (char)Serial.read();
    if (c != '\n' && c != '\r' && c != ' ') return c;
  }
}

// ------------------------------------------------------------------ pasos
bool buscar() {
  chip = 0;
  Serial.println("Buscando el chip (direcciones 0x20 a 0x2F)...");
  for (uint8_t a = 0x20; a <= 0x2F; a++) {
    if (responde(a)) {
      Serial.printf("  responde en 0x%02X\n", a);
      if (!chip) chip = a;
    }
  }
  if (!chip) {
    Serial.println("  Nadie responde. Revisa 3,3 V en VDD33 (pata 12), la tierra, los pull-ups y SDA/SCL.");
    return false;
  }
  uint16_t id = 0, st = 0, cml = 0, wp = 0;
  bool ok = leer(chip, CONFIG_ID, 2, id) && leer(chip, STATUS_WORD, 2, st) && leer(chip, STATUS_CML, 1, cml) && leer(chip, WRITE_PROTECT, 1, wp);
  if (!ok) { Serial.println("  Responde, pero no pude leer sus registros (¿es un MP2884A?)."); return false; }
  Serial.printf("  CONFIG_ID 0x%04X, STATUS_WORD 0x%04X, STATUS_CML 0x%02X, WRITE_PROTECT 0x%02X\n", id, st, cml, wp);
  if (cml & 0x10) Serial.println("  EEPROM en blanco o dañada: no entrega energía hasta grabarlo.");
  for (int k = 0; k < NCONFIGS; k++) {
    const RegMps *r = CONFIGS[k].regs;
    for (int i = 0; i < CONFIGS[k].n; i++)
      if (r[i].cmd == CONFIG_ID && r[i].valor == id && id != 0) Serial.printf("  Ya tiene la configuración de %s.\n", CONFIGS[k].nombre);
  }
  return true;
}

int revisados = 0;
int verificar(const ConfigMps &cfg, bool mostrar) {
  int malos = 0;
  revisados = 0;
  for (int i = 0; i < cfg.n; i++) {
    const RegMps &r = cfg.regs[i];
    if (r.cmd == MFR_USER_PWD) continue;   // solo escritura
    revisados++;
    uint16_t v = 0;
    if (!leer(chip, r.cmd, r.bytes, v)) { malos++; if (mostrar) Serial.printf("  %02Xh %s: no responde\n", r.cmd, r.nombre); continue; }
    if (!igual(r, v)) { malos++; if (mostrar) Serial.printf("  %02Xh %s: tiene 0x%04X, debe ser 0x%04X\n", r.cmd, r.nombre, v, r.valor); }
  }
  return malos;
}

bool grabar(const ConfigMps &cfg) {
  if (chip != cfg.direccion) {
    Serial.printf("Ojo: el chip responde en 0x%02X y esta configuración es para 0x%02X. En su placa la dirección la pone ADDR;\n"
                  "en un zócalo con ADDR a tierra responde en 0x20. ¿Seguir? (s/n)\n", chip, cfg.direccion);
    if (tecla() != 's') { Serial.println("Cancelado."); return false; }
  }
  // 1) si WRITE_PROTECT bloquea, se abre (al final se pone el valor del archivo)
  uint16_t wp = 0;
  if (leer(chip, WRITE_PROTECT, 1, wp) && wp != 0) {
    Serial.printf("WRITE_PROTECT = 0x%02X: lo abro para escribir.\n", wp);
    escribir(chip, WRITE_PROTECT, 0, 1);
  }
  // 2) todos los registros menos la clave (solo escritura) y WRITE_PROTECT (va al final), leyendo cada uno de vuelta
  Serial.printf("Escribiendo %d registros de %s", cfg.n, cfg.nombre);
  int malos = 0, n = 0;
  for (int i = 0; i < cfg.n; i++) {
    const RegMps &r = cfg.regs[i];
    if (r.cmd == MFR_USER_PWD || r.cmd == WRITE_PROTECT) continue;
    uint16_t v = 0;
    bool ok = escribir(chip, r.cmd, r.valor, r.bytes) && leer(chip, r.cmd, r.bytes, v) && igual(r, v);
    if (!ok) { malos++; Serial.printf("\n  %02Xh %s: no quedó (leído 0x%04X, debe ser 0x%04X)", r.cmd, r.nombre, v, r.valor); }
    if (++n % 10 == 0) Serial.print(".");
  }
  Serial.println();
  if (malos) {
    Serial.printf("%d registros no quedaron: NO guardé nada en la EEPROM. Apaga y prende el chip y prueba de nuevo;\n"
                  "si sigue igual, puede tener clave (MFR_USER_PWD): usa el programa de MPS.\n", malos);
    return false;
  }
  // 3) WRITE_PROTECT del archivo
  for (int i = 0; i < cfg.n; i++)
    if (cfg.regs[i].cmd == WRITE_PROTECT) escribir(chip, WRITE_PROTECT, cfg.regs[i].valor, 1);
  // 4) a la EEPROM: STORE_USER_ALL tarda 200 ms y mientras tanto no responde
  Serial.println("Todo igual. Guardando en la EEPROM (STORE_USER_ALL)...");
  if (!enviar(chip, STORE_USER_ALL)) { Serial.println("  No aceptó STORE_USER_ALL: no se guardó."); return false; }
  delay(250);
  unsigned long t0 = millis();
  while (!responde(chip)) {
    if (millis() - t0 > 2000) { Serial.println("  Dejó de responder después de guardar: revisa y vuelve a buscar (r)."); return false; }
    delay(20);
  }
  uint16_t cml = 0;
  leer(chip, STATUS_CML, 1, cml);
  Serial.printf("Guardado (STATUS_CML 0x%02X).\n", cml);
  Serial.println("Ahora apaga y prende el chip (desconecta 3V3 un momento) y presiona v para verificar lo que quedó en la EEPROM.");
  return true;
}

void menu() {
  Serial.println();
  for (int k = 0; k < NCONFIGS; k++)
    Serial.printf("  %d = grabar %s (dirección 0x%02X)\n", k + 1, CONFIGS[k].nombre, CONFIGS[k].direccion);
  Serial.println("  v = verificar contra una configuración   r = buscar de nuevo");
}

int elegir() {
  if (NCONFIGS == 1) return 0;
  Serial.printf("¿Cuál? (1 a %d)\n", NCONFIGS);
  char c = tecla();
  int k = c - '1';
  return k >= 0 && k < NCONFIGS ? k : -1;
}

void setup() {
  Serial.begin(115200);
  delay(300);
  Wire.begin(PIN_SDA, PIN_SCL);
  Wire.setClock(100000);
  Serial.println("Programador de MP2884A (PMBus) - Silicio");
  buscar();
  menu();
}

void loop() {
  char c = tecla();
  if (c == 'r') { buscar(); menu(); return; }
  if (!chip && !buscar()) { menu(); return; }
  if (c == 'v') {
    int k = elegir();
    if (k < 0) { menu(); return; }
    int malos = verificar(CONFIGS[k], true);
    if (malos) Serial.printf("Verificación: %d registros distintos de %s.\n", malos, CONFIGS[k].nombre);
    else Serial.printf("Verificación: los %d registros son iguales a %s. Listo.\n", revisados, CONFIGS[k].nombre);
    menu();
    return;
  }
  int k = c - '1';
  if (k >= 0 && k < NCONFIGS) grabar(CONFIGS[k]);
  menu();
}
```

</details>

### Placa de práctica: ¿qué chip murió?

[![Placa de práctica: ¿qué chip murió?](https://silicio.app/img/ej/19-montaje-es-800.webp)](https://silicio.app/ejemplos/placa-de-practica-que-chip-murio)

Práctica de diagnóstico de una placa de notebook, sin energía (el módulo USB está apagado).

Dos MP2884A iguales (PU23 a la izquierda y PU24 a la derecha) toman VDD3, el riel de 3,3 V de abajo, cada uno por su resistencia de 0 ohm (los cables rojos PR81 y PR253). Uno de los dos viene dañado.

Los tres multímetros están en modo diodo con la punta roja en tierra: el de la izquierda mide el riel VDD3, el del medio la pata 12 (VDD33) de PU23 y el de la derecha la de PU24.

Con los dos cables puestos los tres marcan casi 0 (corto). 1) Borra el cable PR253 y reinicia (F5): si el riel se recupera, el corto estaba del lado de PU24. 2) Compara la pata de PU24 con la de su gemelo PU23.

Así se encuentra el chip dañado sin adivinar. Pasa el mouse por las patas para ver su voltaje.

- 3 multímetros
- 2 controladores MP2884A
- 1 protoboard
- 1 alimentación por USB
