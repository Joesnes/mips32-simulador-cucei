# Proyecto Final — Simulador Web Interactivo MIPS 32 bits (Modalidad B)

**Universidad de Guadalajara / CUCEI — Arquitectura de Computadoras**

Sistema educativo MIPS de 32 bits que ensambla programas en texto MIPS (12 instrucciones, codificación **big-endian** de 1 byte por dirección), carga la imagen en memoria y visualiza paso a paso (**por etapa/ciclo** y **por instrucción**) el `PC`, los 4 bytes reunidos en `IF`, los campos de instrucción, las 12 señales de control, las rutas activas con sus valores en **Binario y Decimal**, los 4 buffers intermedios (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`), el banco de registros y la memoria de datos.

## Enlaces de Entrega (Versión Evaluable)

- **Reporte Técnico publicado (GitHub Pages):** https://joesnes.github.io/mips32-simulador-cucei/
- **Simulador Web operativo (Modalidad B):** https://joesnes.github.io/mips32-simulador-cucei/simulador/
- **Repositorio en GitHub:** https://github.com/Joesnes/mips32-simulador-cucei
- **Etiqueta de versión evaluable:** `v1.0.0`

## Equipo y Responsabilidades

| Integrante | GitHub | Módulos principales | Ficha individual |
|---|---|---|---|
| **Alejandro Espinoza** | `@Joesnes` | Contratos ISA, núcleo CPU multiciclo (`SRC/core/cpu/`), simulador web (`SRC/simulator/`), diagramas SVG (`DOCS/site/assets/`), `traza_R.md`, pruebas ISA/integración y CI/CD | [ficha_alejandro_espinoza.md](DOCS/ficha_alejandro_espinoza.md) |
| **Fares Khalifa** | `@Fares1011` | Ensamblador 2 pasadas y CLI (`SRC/core/assembler/`), algoritmo *Selection Sort*, ejemplos R/I/J y `datasets.json` (`SRC/programs/`), `traza_I.md`, `traza_J.md`, `test_report.md` y Reporte Técnico (`DOCS/site/`) | [ficha_fares_khalifa.md](DOCS/ficha_fares_khalifa.md) |

## Estructura del Repositorio

- `RTL/`: Referencia de los módulos Verilog vistos en clase (`ALU.v`, `BR.v`, `BBVA.v` y testbenches) junto con [`RTL/README.md`](RTL/README.md) documentando las correcciones aplicadas en la Modalidad B (`$zero` protegido y `slt` con signo).
- `SRC/`:
  - `SRC/core/types.ts` y `SRC/core/isa.ts`: contratos compartidos e ISA de 12 instrucciones (`add`, `sub`, `and`, `or`, `slt`, `addi/addiu`, `ori`, `lw`, `sw`, `beq`, `bne`, `j`).
  - `SRC/core/assembler/`: ensamblador de 2 pasadas (`lexer.ts`, `encoder.ts`, `assembler.ts`) y CLI (`cli.ts`).
  - `SRC/core/cpu/`: ALU, banco de registros, memorias big-endian, unidad de control y CPU multiciclo de 5 etapas (`cpu.ts`).
  - `SRC/programs/`: algoritmo completo [`selection_sort.asm`](SRC/programs/selection_sort.asm) (`.hex` y `.lst`), `datasets.json` (3 entradas) y ejemplos `examples/tipo_r.asm`, `tipo_i.asm`, `tipo_j.asm`.
  - `SRC/simulator/`: aplicación web React 18 + TypeScript + Vite.
- `VERIF/`:
  - `VERIF/tests/`: 7 suites automatizadas con Vitest (**111/111 pruebas en verde**).
  - `VERIF/traces/`: generador `generar_trazas.ts` y trazas reproducibles [`traza_R.md`](VERIF/traces/traza_R.md), [`traza_I.md`](VERIF/traces/traza_I.md) y [`traza_J.md`](VERIF/traces/traza_J.md).
  - `VERIF/results/`: [`test_report.md`](VERIF/results/test_report.md) con tabla Esperado vs Observado para las 3 entradas.
- `DOCS/`:
  - `DOCS/site/`: Reporte Técnico estático publicado en GitHub Pages (`index.html`, `styles.css` y diagramas SVG en `DOCS/site/assets/`).
  - Gestión y evidencias: [`propuesta_algoritmo.md`](DOCS/propuesta_algoritmo.md), [`cronograma.md`](DOCS/cronograma.md), [`acuerdos_y_problemas.md`](DOCS/acuerdos_y_problemas.md), [`declaracion_ia.md`](DOCS/declaracion_ia.md), guías del equipo y fichas individuales.

## Requisitos y Reproducción Paso a Paso

Requiere **Node.js 20+** y **Git**. *(En Windows con PowerShell restringido, usar `npm.cmd` y `npx.cmd`.)*

```bash
# 1. Clonar e instalar dependencias exactas
git clone https://github.com/Joesnes/mips32-simulador-cucei.git
cd mips32-simulador-cucei/SRC
npm ci

# 2. Verificar tipos TypeScript y ejecutar las 111 pruebas automatizadas (VERIF/)
npm run typecheck
npm test

# 3. Regenerar la imagen cargable (.hex 1 byte/dir big-endian) y listado (.lst) desde el ASM
npm run assemble -- programs/selection_sort.asm

# 4. Regenerar las trazas R, I y J desde la ejecución real de la CPU
npx tsx ../VERIF/traces/generar_trazas.ts

# 5. Ejecutar el simulador web en modo desarrollo local
npm run dev

# 6. Compilar la versión de producción del simulador (genera SRC/simulator/dist/)
npm run build
```

### Cómo cargar y ejecutar en el Simulador Web
1. Abre https://joesnes.github.io/mips32-simulador-cucei/simulador/ (o ejecuta `npm run dev` en `SRC/`).
2. Selecciona un programa en el selector de presets (*Selection Sort*, *Ejemplo Tipo R*, *Ejemplo Tipo I* o *Ejemplo Tipo J*) y, para *Selection Sort*, elige una de las 3 entradas precargadas (*Caso estándar*, *Negativos y duplicados* o *Caso borde N = 1*).
3. Haz clic en **Ensamblar y cargar** para generar los bytes big-endian y cargar `IMem` y `DMem`.
4. Usa **Paso etapa (ciclo)** para recorrer `IF → ID → EX → MEM → WB` observando los cambios en los buffers `IF/ID`, `ID/EX`, `EX/MEM` y `MEM/WB`, **Paso instrucción** para avanzar una instrucción completa, o **Ejecutar** para llegar al autosalto observable (`fin: j fin`).
5. Haz clic en cualquier módulo del datapath para inspeccionar sus **Entradas** y **Salidas** exactas en binario y decimal.

## Documentación y Evidencias

- [Propuesta del algoritmo Selection Sort](DOCS/propuesta_algoritmo.md)
- [Reporte de pruebas y tabla Esperado vs Observado](VERIF/results/test_report.md)
- [Trazas reproducibles: Tipo R](VERIF/traces/traza_R.md) · [Tipo I](VERIF/traces/traza_I.md) · [Tipo J](VERIF/traces/traza_J.md)
- [Cronograma de 8 días](DOCS/cronograma.md)
- [Registro de acuerdos, decisiones y problemas](DOCS/acuerdos_y_problemas.md)
- [Declaración de uso de IA por módulo](DOCS/declaracion_ia.md)
- [Guía de Git/GitHub](DOCS/GUIA_EQUIPO_Y_GITHUB.md) · [Contratos y tareas de Fares Khalifa](DOCS/TAREAS_FARES_KHALIFA.md)
