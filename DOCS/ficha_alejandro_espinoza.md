# Ficha de Evidencia Individual — Alejandro Espinoza

- **Integrante:** Alejandro Espinoza (`@Joesnes`)
- **Materia:** Arquitectura de Computadoras — Universidad de Guadalajara / CUCEI
- **Modalidad:** Modalidad B — Simulador Web Interactivo MIPS de 32 bits (Multiciclo 5 etapas)
- **Compañero de equipo:** Fares Khalifa (`@Fares1011`)

---

## 1. Enlaces comunes del equipo (versión evaluable)

- **Reporte Técnico publicado (GitHub Pages):** https://joesnes.github.io/mips32-simulador-cucei/
- **Simulador Web operativo (Modalidad B):** https://joesnes.github.io/mips32-simulador-cucei/simulador/
- **Repositorio en GitHub:** https://github.com/Joesnes/mips32-simulador-cucei
- **Versión fijada (etiqueta de entrega):** [`v1.0.0`](https://github.com/Joesnes/mips32-simulador-cucei/releases/tag/v1.0.0) *(se etiqueta sobre `main` tras integrar ambas fichas individuales y conclusiones finales)*
- **Declaración de uso de IA:** [`DOCS/declaracion_ia.md`](https://github.com/Joesnes/mips32-simulador-cucei/blob/main/DOCS/declaracion_ia.md)

---

## 2. Contribuciones verificables en GitHub (4 pts)

Todo mi trabajo se integró en `main` mediante ramas dedicadas, integración continua (CI con `typecheck`, `test` y `build`) y revisión cruzada con Fares Khalifa:

| Día | PR / Commit | Módulos entregados | Evidencia / Pruebas |
|---|---|---|---|
| Día 1 | [`0870b47`](https://github.com/Joesnes/mips32-simulador-cucei/commit/0870b47) | Estructura `RTL/DOCS/VERIF/SRC`, respaldo `RTL/referencia/` (`ALU.v`, `BR.v`, `BBVA.v`), contratos congelados `SRC/core/types.ts` e `isa.ts`, `alu.ts`, `registerFile.ts`, flujos CI y GitHub Pages (`.github/workflows/`). | `VERIF/tests/smoke.test.ts` (6 pruebas: ALU, `slt` con signo y protección de `$zero`). |
| Día 2 | [PR #3](https://github.com/Joesnes/mips32-simulador-cucei/pull/3) · [`208359f`](https://github.com/Joesnes/mips32-simulador-cucei/commit/208359f) | Memorias Big-Endian (`memory.ts`, 1 byte/dir, reunión de 4 bytes), Unidad de Control (`controlUnit.ts`), FSM multiciclo de 5 etapas (`cpu.ts`) y buffers `IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB` para instrucciones Tipo R. | `VERIF/tests/isa.test.ts` (pruebas Tipo R: `add`, `sub`, `and`, `or`, `slt`). |
| Día 2–3 | [PR #5](https://github.com/Joesnes/mips32-simulador-cucei/pull/5) · [`603ea72`](https://github.com/Joesnes/mips32-simulador-cucei/commit/603ea72) | Estandarización de nombres del equipo en toda la documentación y estructuración de `DOCS/declaracion_ia.md` por módulo. | Revisión cruzada aprobada por `@Fares1011`. |
| Día 3 | [PR #6](https://github.com/Joesnes/mips32-simulador-cucei/pull/6) · [`6d91e1b`](https://github.com/Joesnes/mips32-simulador-cucei/commit/6d91e1b) | Extensión completa de `controlUnit.ts` y `cpu.ts` para instrucciones Tipo I (`addi/addiu`, `ori`, `lw`, `sw`, `beq`, `bne`), extensión con signo/ceros, validación de alineación a 4 y rango en memoria de datos. | `VERIF/tests/isa.test.ts` (13 pruebas cubriendo R + I y accesos inválidos). |
| Día 4 | [PR #8](https://github.com/Joesnes/mips32-simulador-cucei/pull/8) · [`bf2dc3a`](https://github.com/Joesnes/mips32-simulador-cucei/commit/bf2dc3a) | Instrucción `j` (`0x02`) completando las 12/12 instrucciones ISA, detección de autosalto final (`HALTED_SELFLOOP`) y búsqueda fuera de rango/desalineada. | `VERIF/tests/integration.test.ts` (9 pruebas end-to-end exigidas en la pág. 5). |
| Días 5–6 | [PR #10](https://github.com/Joesnes/mips32-simulador-cucei/pull/10) · [`674964c`](https://github.com/Joesnes/mips32-simulador-cucei/commit/674964c) | Simulador web interactivo (`SRC/simulator/`): `DatapathSVG.tsx`, `datapathModel.ts`, `numberFormat.ts`, `ControlSignalsPanel.tsx`, `GuideModal.tsx` y paneles unificados en tema oscuro estilo Apple, 100% Binario/Decimal y sin adelanto entre etapas. | `VERIF/tests/datapathView.test.ts` (9 pruebas de progresión estricta de buffers y rutas). |
| Día 7 | [PR #13](https://github.com/Joesnes/mips32-simulador-cucei/pull/13) · [`870d953`](https://github.com/Joesnes/mips32-simulador-cucei/commit/870d953) | 3 diagramas SVG propios (`DOCS/site/assets/datapath-multiciclo.svg`, `reunion-big-endian.svg`, `buffers-multiciclo.svg`), traza reproducible Tipo R (`VERIF/traces/traza_R.md`) y carga directa de presets `.asm?raw` + `datasets.json`. | `VERIF/tests/traces.test.ts` (4 pruebas) · Suite total: **111/111 pruebas en verde**. |

Además, realicé la revisión de código, pruebas de integración y *merge* de los PRs de Fares Khalifa ([PR #2](https://github.com/Joesnes/mips32-simulador-cucei/pull/2), [PR #4](https://github.com/Joesnes/mips32-simulador-cucei/pull/4), [PR #7](https://github.com/Joesnes/mips32-simulador-cucei/pull/7), [PR #9](https://github.com/Joesnes/mips32-simulador-cucei/pull/9), [PR #11](https://github.com/Joesnes/mips32-simulador-cucei/pull/11), [PR #12](https://github.com/Joesnes/mips32-simulador-cucei/pull/12) y [PR #14](https://github.com/Joesnes/mips32-simulador-cucei/pull/14)).

---

## 3. Traza anotada reproducible — Formato Tipo R (4 pts)

La traza completa se encuentra en [`VERIF/traces/traza_R.md`](../VERIF/traces/traza_R.md) y corresponde a la instrucción real **`slt $t5, $t4, $t3`** del programa `SRC/programs/selection_sort.asm` (línea 27), núcleo de comparación con signo del algoritmo de ordenamiento por selección.

### Cómo reproducir exactamente esta traza
1. **Por terminal (regeneración y verificación automática):**
   ```bash
   cd SRC
   npm ci
   npx tsx ../VERIF/traces/generar_trazas.ts
   npm test
   ```
   El test `VERIF/tests/traces.test.ts` valida que el contenido de `VERIF/traces/traza_R.md` coincide byte a byte con la ejecución real de `MipsCpu`.
2. **En el simulador web:** abrir https://joesnes.github.io/mips32-simulador-cucei/simulador/, elegir el preset **Selection Sort** con **Entrada 1 (Caso estándar)** (`N = 5`, `[25, 4, 17, 1, 9]`), pulsar **Ensamblar y cargar**, y avanzar 12 instrucciones hasta `PC = 48` (`0x00000030`, ciclo 60); luego avanzar 5 ciclos (`IF → ID → EX → MEM → WB`).

### Resumen técnico de la traza (`PC = 0x00000030` / decimal `48`)
- **Búsqueda Big-Endian (`IF`, ciclo 61):**
  - Bytes leídos en `mem[48..51]`: `01 8B 68 2A` (`00000001 10001011 01101000 00101010`).
  - Palabra de 32 bits reunida en `IF/ID.instruction`: `0x018B682A` = `000000 01100 01011 01101 00000 101010`.
  - `IF/ID.pcPlus4 = 0x00000034` (`52`).
- **Decodificación y lectura del Banco de Registros (`ID`, ciclo 62):**
  - Campos Tipo R: `opcode = 000000` (0), `rs = 01100` (`$12 = $t4`), `rt = 01011` (`$11 = $t3`), `rd = 01101` (`$13 = $t5`), `shamt = 00000` (0), `funct = 101010` (`42 = 0x2A`, `slt`).
  - Banco de registros lee `A = R[$t4] = 4` (`A[1]`) y `B = R[$t3] = 25` (`A[0]`), guardándolos en `ID/EX`.
  - Señales de control generadas: `RegDst=1`, `ALUSrc=0`, `ExtOp=NONE`, `MemToReg=0`, `RegWrite=1`, `MemRead=0`, `MemWrite=0`, `Branch=0`, `BranchNe=0`, `Jump=0`, `ALUOp=10`, `ALUctl=0111` (SLT con signo).
- **Ejecución (`EX`, ciclo 63):**
  - Como `ALUSrc = 0`, la ALU recibe `A = 4` y `B = 25`. Con `ALUctl = 0111` evalúa `4 < 25` en complemento a dos → `EX/MEM.aluResult = 1`, `Zero = 0`.
  - El mux `RegDst = 1` selecciona `writeReg = rd = 13 ($t5)` y `nextPC = 0x00000034` (`52`).
- **Memoria (`MEM`, ciclo 64):**
  - `MemRead = 0` y `MemWrite = 0`: no accede a memoria de datos; `ALUOut = 1` pasa por *bypass* hacia `MEM/WB.writeBackData = 1`.
- **Escritura (`WB`, ciclo 65):**
  - `MemToReg = 0` y `RegWrite = 1`: escribe `1` en `$t5 ($13)` y actualiza `PC = 0x00000034` (`52`).
- **Estado verificable Antes → Después:**
  - `PC`: `48 (0x30)` → `52 (0x34)` · Ciclo: `60` → `65` · `$t5 ($13)`: `0` → `1` · Memoria de datos: sin cambios.

---

## 4. Conclusión sobre decisiones y correcciones propias (2 pts)

Durante la implementación de la ruta de datos y el simulador web tomé dos decisiones técnicas clave respaldadas por pruebas automatizadas:

1. **Corrección de bugs heredados del RTL de clase (`RTL/referencia/BR.v` y `ALU.v`):** al auditar los módulos Verilog de referencia al inicio del proyecto, identifiqué que `BR.v` no bloqueaba escrituras al registro `$zero ($0)` y que `ALU.v` implementaba `slt` con comparación `<` sin signo (`unsigned`). Sin corregir ambos defectos, la Entrada 2 de *Selection Sort* (que ordena enteros negativos como `-12`, `-5` y `0`) fallaría porque cualquier número negativo en complemento a dos tiene el bit 31 en `1` y sería evaluado erróneamente como mayor que los positivos. En `SRC/core/cpu/registerFile.ts` y `SRC/core/cpu/alu.ts` protegí `$zero` en hardware (descartando silenciosamente escrituras a `AW = 0`) e implementé `slt` con comparación explícita de enteros con signo de 32 bits (`(a | 0) < (b | 0)`), verificándolo en `smoke.test.ts`, `isa.test.ts` y `algorithm.test.ts`.
2. **Eliminación del adelanto de etapas (*peek-ahead*) y rediseño didáctico 100% Binario/Decimal en el simulador:** en la primera versión visual del simulador (PR #10), los bloques de `ID` y `EX` ya anticipaban valores decodificados mientras la CPU apenas estaba en `IF`, y mezclar hexadecimal con binario dificultaba distinguir qué bits cambiaban en cada ciclo. Decidí refactorizar `datapathModel.ts` y `numberFormat.ts` para aplicar una compuerta estricta por etapa alcanzada (`IF → ID → EX → MEM → WB`), mostrar exclusivamente **Binario y Decimal** en toda la interfaz, incorporar una tabla de **Lo que RECIBE** vs **Lo que ENTREGA** al inspeccionar cualquier bloque y cubrir esa invariante con 9 pruebas en `VERIF/tests/datapathView.test.ts`. Con ello, el simulador refleja fielmente cómo los 4 bytes de instrucción se convierten en señales de control y cambian los buffers ciclo a ciclo.
