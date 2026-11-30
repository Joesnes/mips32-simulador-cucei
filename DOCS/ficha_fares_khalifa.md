# Ficha de Evidencia Individual — Fares Khalifa

- **Integrante:** Fares Khalifa (`@Fares1011`)
- **Materia:** Arquitectura de Computadoras — Universidad de Guadalajara / CUCEI
- **Modalidad:** Modalidad B — Simulador Web Interactivo MIPS de 32 bits (multiciclo de 5 etapas)
- **Compañero de equipo:** Alejandro Espinoza (`@Joesnes`)

## 1. Enlaces comunes del equipo (versión evaluable)

- **Reporte Técnico publicado (GitHub Pages):** https://joesnes.github.io/mips32-simulador-cucei/
- **Simulador Web operativo:** https://joesnes.github.io/mips32-simulador-cucei/simulador/
- **Repositorio en GitHub:** https://github.com/Joesnes/mips32-simulador-cucei
- **Versión fijada (etiqueta de entrega):** [`v1.0.0`](https://github.com/Joesnes/mips32-simulador-cucei/releases/tag/v1.0.0) *(se etiqueta sobre `main` al integrar ambas fichas)*
- **Declaración de uso de IA:** [`DOCS/declaracion_ia.md`](https://github.com/Joesnes/mips32-simulador-cucei/blob/main/DOCS/declaracion_ia.md)

## 2. Contribuciones verificables en GitHub

### Pull Requests propios (todos revisados y mezclados por Alejandro)

| PR | Día | Contenido | Archivos principales |
|---|---|---|---|
| [#2](https://github.com/Joesnes/mips32-simulador-cucei/pull/2) | 1 | Propuesta de Selection Sort: pseudocódigo por desplazamientos, mapas de registros y memoria, 3 entradas | `DOCS/propuesta_algoritmo.md` |
| [#4](https://github.com/Joesnes/mips32-simulador-cucei/pull/4) | 2 | Ensamblador de 2 pasadas tipo R, etiquetas, comentarios y diagnósticos por línea | `SRC/core/assembler/*`, `VERIF/tests/assembler.test.ts` |
| [#7](https://github.com/Joesnes/mips32-simulador-cucei/pull/7) | 3 | Instrucciones tipo I con validación de rangos, ejemplos `tipo_r`/`tipo_i`, `.hex`/`.lst` y CLI | `SRC/core/assembler/*`, `SRC/programs/examples/*` |
| [#9](https://github.com/Joesnes/mips32-simulador-cucei/pull/9) | 4 | Instrucción `j`, `selection_sort.asm`, `tipo_j.asm`, `datasets.json` y prueba del algoritmo | `SRC/programs/*`, `VERIF/tests/algorithm.test.ts` |
| [#11](https://github.com/Joesnes/mips32-simulador-cucei/pull/11) | 5–6 | Trazas I/J generadas desde la CPU y reporte de pruebas (esperado vs observado) | `VERIF/traces/*`, `VERIF/results/test_report.md` |
| [#12](https://github.com/Joesnes/mips32-simulador-cucei/pull/12) | 5–6 | Mis filas de la declaración de uso de IA | `DOCS/declaracion_ia.md` |
| [#14](https://github.com/Joesnes/mips32-simulador-cucei/pull/14) | 7 | Sitio del Reporte Técnico | `DOCS/site/index.html`, `DOCS/site/styles.css` |

### Commits representativos

| Commit | Qué demuestra |
|---|---|
| [`8772841`](https://github.com/Joesnes/mips32-simulador-cucei/commit/8772841) | Ensamblador de 2 pasadas (tabla de etiquetas, codificación R, imagen big-endian y diagnósticos) |
| [`cf174dd`](https://github.com/Joesnes/mips32-simulador-cucei/commit/cf174dd) | Rangos de inmediatos y desplazamiento de `beq`/`bne` en palabras |
| [`a5af927`](https://github.com/Joesnes/mips32-simulador-cucei/commit/a5af927) | `j` con validación de alineación y región de 256 MiB |
| [`829434c`](https://github.com/Joesnes/mips32-simulador-cucei/commit/829434c) | `selection_sort.asm` con su imagen `.hex` y listado `.lst` |
| [`1911aae`](https://github.com/Joesnes/mips32-simulador-cucei/commit/1911aae) | Las 3 entradas y su verificación en `MipsCpu` |
| [`f77b452`](https://github.com/Joesnes/mips32-simulador-cucei/commit/f77b452) | Trazas reproducibles I y J |

### Revisiones cruzadas (aprobé los PRs de Alejandro)

| PR | Revisión |
|---|---|
| [#3](https://github.com/Joesnes/mips32-simulador-cucei/pull/3) | CPU tipo R: comprobé que un programa R generado con mi ensamblador da los registros esperados en su CPU |
| [#6](https://github.com/Joesnes/mips32-simulador-cucei/pull/6) | Señales de control tipo I (extensión con signo/ceros, `beq`/`bne`) |
| [#8](https://github.com/Joesnes/mips32-simulador-cucei/pull/8) | Instrucción `j` y detección del autosalto |
| [#10](https://github.com/Joesnes/mips32-simulador-cucei/pull/10) | Interfaz del simulador; sugerí importar los `.asm` en vez de copiarlos, porque las copias de `tipo_r`/`tipo_i` estaban desactualizadas (se aplicó en #13) |
| [#13](https://github.com/Joesnes/mips32-simulador-cucei/pull/13) | Diagramas SVG, traza R y presets `.asm?raw` |

## 3. Traza anotada reproducible — Tipo I: `lw $s1, 0($zero)`

Traza completa: [`VERIF/traces/traza_I.md`](https://github.com/Joesnes/mips32-simulador-cucei/blob/main/VERIF/traces/traza_I.md).

### Cómo reproducir esta traza

1. Desde `SRC/`: `npx tsx ../VERIF/traces/generar_trazas.ts` regenera la traza ejecutando `selection_sort.asm` en `MipsCpu`; `npm test` verifica que el archivo guardado coincide (`VERIF/tests/traces.test.ts`).
2. En el simulador: cargar *Selection Sort*, elegir la **Entrada 1** (`[25, 4, 17, 1, 9]`), ensamblar y avanzar una instrucción; la siguiente es esta `lw` en `PC = 0x00000004`.

### Anotación etapa por etapa (`PC = 0x00000004`, ciclos 6 a 10)

- **Qué hace en el programa:** es la segunda instrucción de Selection Sort; carga `N` (el número de elementos) desde la dirección `0x0000` de la memoria de datos al registro `$s1`, que después se usa para calcular el límite `N × 4`.
- **IF — búsqueda big-endian:** se leen los bytes de las direcciones 4, 5, 6 y 7: `8C 11 00 00`. Concatenados del más significativo al menos significativo forman `0x8C110000`. `IF/ID` guarda el PC (`0x04`), `PC + 4` (`0x08`), los 4 bytes y la palabra.
- **ID — decodificación:** `100011 | 00000 | 10001 | 0000000000000000` → opcode `0x23` (`lw`), `rs = 0` (`$zero`), `rt = 17` (`$s1`), inmediato `0`. El control activa `ALUSrc = 1` (el operando B es el inmediato), `ExtOp = SIGN`, `MemRead = 1`, `MemToReg = 1`, `RegWrite = 1` y `RegDst = 0` (el destino es `rt`, no `rd`). `ID/EX` guarda `A = R[$zero] = 0` y el inmediato extendido `0`.
- **EX — dirección efectiva:** la ALU suma (`ALUctl = 0010`): `A + inmediato = 0 + 0 = 0`. Esa es la dirección a leer. No es rama ni salto, así que el siguiente PC es `PC + 4 = 0x08`.
- **MEM — lectura:** se leen los 4 bytes de las direcciones 0 a 3 (`00 00 00 05`, big-endian) → `MDR = 5`. Como `MemToReg = 1`, el dato a escribir es el de memoria, no el de la ALU.
- **WB — escritura:** `$s1 ← 5` y `PC ← 0x08`.
- **Antes → después:** `$s1: 0 → 5`, `PC: 0x04 → 0x08`, ciclo `5 → 10`. No cambia la memoria (`lw` solo lee).
- **Lo que comprueba:** la reunión de 4 bytes big-endian, que en tipo I el destino es `rt`, que la dirección efectiva es `R[rs] + extensión con signo del desplazamiento` y que `MemToReg` elige el dato de memoria.

## 4. Conclusión sobre una decisión o corrección propia

**Decisión: comprobar que todo funcionara junto antes de aprobar.**

Una decisión que tomé fue no dar por terminado algo solo porque cada parte funcionaba por separado. El día que mi ensamblador y el procesador de mi compañero estaban listos, cada uno en su propia versión (PR #3 y PR #4), pedí revisar otra vez y comprobar que las dos partes funcionaran juntas antes de unirlas al proyecto. Las combinamos en una copia de prueba y todas las pruebas pasaron, así que pudimos unirlas con confianza. Desde ahí lo hicimos así cada vez. Aprendí que en un trabajo en equipo lo importante no es que tu parte funcione, sino que funcione con la de los demás.
