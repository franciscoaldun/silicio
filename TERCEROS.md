# Componentes de terceros

Silicio usa estos componentes de terceros (gracias), cada uno con su propia licencia:

- Dear ImGui (docking) - Omar Cornut - MIT - https://github.com/ocornut/imgui
- ImPlot - Evan Pezent - MIT - https://github.com/epezent/implot
- GLFW 3.4 - zlib/libpng - https://www.glfw.org
- miniz - Rich Geldreich y otros - MIT - https://github.com/richgel999/miniz
- nlohmann/json - Niels Lohmann - MIT - https://github.com/nlohmann/json
- QR Code generator (C++) - Project Nayuki - MIT - https://github.com/nayuki/QR-Code-generator
- Fuente Inter - Rasmus Andersson - SIL Open Font License 1.1
- Fuentes DejaVu - Bitstream Vera / dominio público (ver data/fuentes)

Datos:
- Bibliotecas de huellas de KiCad (data/huellas/kicad.json.z, convertidas) - colaboradores de KiCad -
  CC-BY-SA 4.0 con la excepción de KiCad: los diseños que las usan no quedan sujetos a la licencia -
  https://gitlab.com/kicad/libraries/kicad-footprints. Ver data/huellas/LICENCIA-KICAD.txt.

Del mismo autor de Silicio, con licencia MIT:
- SDK para programar el ESP32-C3 (data/sdk/esp32c3) y los ejemplos de herramientas/ejemplos_c3.

No viene en la edición pública (licencia de uso no comercial):
- Netlist del Zilog Z80: Visual 6502 / Z80Explorer (Goran Devic) - CC BY-NC-SA 4.0. Ver data/chips/LEEME.txt.

Para Verilog (van como programas aparte, en herramientas\yosys):
- Yosys - Claire Xenia Wolf y colaboradores (YosysHQ) - licencia ISC - https://github.com/YosysHQ/yosys
- ABC (síntesis lógica, dentro de Yosys) - Berkeley Logic Synthesis and Verification Group - licencia propia
  de UC Berkeley que permite usarlo y distribuirlo con su aviso - https://github.com/berkeley-abc/abc
Para escribir y compilar los programas del ESP32-C3 dentro de Silicio (programa aparte, en herramientas\zig):
- Zig, con clang y lld de LLVM - Andrew Kelley y colaboradores - licencia MIT (LLVM: Apache 2.0 con excepción
  LLVM) - https://ziglang.org
Programas que Silicio baja la primera vez que hacen falta, desde la página de sus autores (no vienen dentro de Silicio: cada uno
corre aparte, sin cambios, con su propia licencia; en Ajustes se puede pedir que no se bajen solos):
- Open Image Denoise, limpia las fotos 3D - Intel Corporation - Apache-2.0 - https://www.openimagedenoise.org
- Freerouting, traza las pistas de las placas - Alfons Wirtz, Andras Fuchs y colaboradores - GPL-3.0 - https://freerouting.org
- ngspice, el simulador de circuitos de la segunda opinión - The ngspice team - BSD de 3 cláusulas - https://ngspice.sourceforge.io
Y si la persona los pide:
- Icarus Verilog - Stephen Williams y colaboradores - GPL-2.0 o posterior - https://github.com/steveicarus/iverilog
- Verilator - Wilson Snyder y colaboradores - LGPL-3.0 o Artistic-2.0 - https://www.veripool.org/verilator
- GTKWave - Tony Bybell y colaboradores - GPL-2.0 o posterior - https://gtkwave.sourceforge.net
- KLayout - Matthias Köfferlein y colaboradores - GPL-3.0 o posterior - https://www.klayout.de
- LibreLane, con OpenROAD, OpenSTA, Magic, Netgen y otros, en el Linux de Windows - Apache 2.0 (cada programa, la suya) -
  https://github.com/librelane/librelane
- KiCad, que instala la persona; Silicio lo usa para revisar las placas - The KiCad Developers - GPL-3.0 - https://www.kicad.org
Editor de código:
- ImGuiColorTextEdit - Johan A. Goossens (y Balázs Jákó, autor original) - MIT -
  https://github.com/goossens/ImGuiColorTextEdit
En el iPad (dentro de la app, como WebAssembly; los corre el motor de Safari):
- Yosys y ABC compilados a WebAssembly por YoWASP (whitequark y colaboradores) - ISC - https://yowasp.org
- Clang, LLD y compiler-rt de LLVM, compilados a WebAssembly con la receta de YoWASP - Apache 2.0 con
  excepción LLVM - https://llvm.org/LICENSE.txt
