<!-- claude-projects-attribution: {"github_login":"adriaansaeez"} -->
_Requested by **Adrián** · [project thread](https://claude.ai/code/project/chan_014HvYMo8qzk6DJoC8SNPrWe?thread=cmsg_014HvYMo8qzk6DJoC8SNPrWeKzrz1ArHDUYrvqwvLCGX6K)_

## Change

La biblioteca MCP no tenía farmacias. Este PR añade `/mcp/farmacias` con dos herramientas de solo lectura:

- `provincias`: las 52 provincias con su código INE, la web oficial de guardias de su colegio y si este servidor lee
  sus turnos (`lee_turnos`).
- `farmacias_guardia { municipio?, provincia?, fecha? }`: las farmacias de guardia de un municipio (basta el nombre: la
  provincia se deduce con la relación de municipios del INE) o de una provincia, en una fecha. Cada una con
  dirección, teléfono, coordenadas, horario con inicio y fin, tipo de guardia y `abierta_ahora` si la consulta es de
  hoy. De madrugada añade las guardias que empezaron ayer y siguen abiertas.

Es un port a TypeScript de esas dos herramientas de [farmacias-cli](https://github.com/adriaansaeez/farmacias-cli)
(MIT), como `packages/renfe` lo es de renfe-cli y `packages/alsa` de queguagua: cada herramienta devuelve el mismo JSON
que la herramienta MCP equivalente de la CLI. Los medicamentos de la CLI (CIMA) se quedan fuera: ya los cubre #311.

**Cobertura: 18 de 52 provincias**, con los tres adaptadores que más provincias cubren y sin dependencias nuevas:

- `cgcof`, el buscador del Consejo General: Badajoz, Burgos, La Rioja, Málaga, Salamanca, Zaragoza, Ceuta y Melilla.
  Sus páginas son listas planas de `<div>` y `<li>`, así que se leen con expresiones regulares en vez de añadir un
  parser de HTML.
- `cofcam`, la API de los colegios de Castilla-La Mancha: Albacete, Ciudad Real, Cuenca, Guadalajara y Toledo.
- `vcomm`, el plugin de WordPress de Almería, Cádiz, Las Palmas, Ourense y Sevilla.

Madrid, Castellón, Álava, Alicante, Cantabria, Murcia y Pontevedra van en #PR_B, que depende de este. Mientras, esas
provincias y las demás responden `cobertura: "enlace_oficial"`, `farmacias: null` y la web oficial de su colegio.

Lo que el servidor no inventa:

- Si no lee una provincia, o la web de su colegio responde algo que no sabe leer, devuelve `farmacias: null` con el
  enlace oficial y el motivo, nunca una lista vacía.
- Un municipio que no aparece en la fuente da también el enlace oficial, con la lista de dónde sí hay guardias: puede
  que no tenga guardia propia o que la fuente escriba su nombre de otra manera. Castilla-La Mancha se pide entera y se
  filtra aquí, porque su API busca `localidad` por subcadena literal y «El Acebrón» no encuentra «ACEBRON, EL».
- Si las guardias de anoche no se pueden leer, lo dice en `avisos`.
- Si la web no responde, es un error `upstream`, no «ninguna de guardia».
- Un nombre o teléfono que la fuente no publica sale como `null`, y un horario sin horas deja `inicio`, `fin` y
  `abierta_ahora` en `null`, con un aviso.
- En Canarias, «hoy» y `abierta_ahora` van con la hora de las islas.

Como la CLI, hace como mucho una petición por segundo a cada web de colegio, con un User-Agent propio, y no intenta
saltarse ningún captcha ni bloqueo.

Además: entrada en el catálogo (categoría Consumo) con icono de Lucide, porque cada provincia tiene su colegio y no
hay un logotipo común, y su escena en `escenas-mcp/template.html` capturada a 3x y sin fondo
(`lib/mcp/escenas/farmacias.png`).

## Verification

| Comprobación                                                   | Resultado                                                         |
| -------------------------------------------------------------- | ----------------------------------------------------------------- |
| `pnpm lint`, `pnpm knip`, `pnpm check:workspaces`              | ✅                                                                |
| `pnpm typecheck`                                               | ✅                                                                |
| `pnpm test`                                                    | ✅ 223 de 224 (10 en `port.test.ts`); el que falla, ver abajo     |
| `pnpm build`                                                   | ✅                                                                |
| `pnpm format:check`                                            | ✅                                                                |

`tests/mcp-get.test.ts` («pasa los sí/no como booleano») falla igual en `main` en el mismo equipo: depende de la red.

**Tests:** `port.test.ts`, sin red, con respuestas reales recortadas y sin los nombres de los titulares (`testdata/`),
o sintéticas donde se dice. Cubren el buscador del Consejo General en Latin-1, los turnos de la noche anterior de
Castilla-La Mancha, el motor vcomm de Sevilla, las guardias de anoche con `fecha` de hoy de madrugada, la hora de
Canarias, El Acebrón y un municipio que la fuente no lista, una página ilegible, una provincia sin adaptador, una
fuente caída y un municipio repetido. Los tres de la revisión (fecha de hoy, Canarias, El Acebrón) fallan sin el
arreglo.

**Contra las webs reales:** probado en vivo el 17/12/2026 de madrugada desde un portátil, con el port y con la CLI a
la vez: las mismas farmacias en las consultas de estas tres familias (10 en Marbella, 9 en Toledo, 46 en Sevilla, 7 en
Cádiz, entre otras). Los cambios de la revisión no se han vuelto a probar en vivo. No está comprobado desde Vercel.

**Revisión independiente:** Claude Code con Sonnet 5.5 en un contexto nuevo, con las Code Review Rules de `AGENTS.md`,
antes y después de los cambios de la revisión. En esta última pasada no encontró fallos en este PR (sí en el
segundo, ya corregidos allí).

## Impact

- **Superficie pública nueva:** endpoint `/mcp/farmacias`, su ficha en `/developers/mcp/farmacias` y la entrada en la
  biblioteca. `tests/mcp-preguntar.test.ts` fija la lista del catálogo y por eso se añade `farmacias`.
- Nuevo workspace `@reforma-digital/farmacias`. **Sin dependencias nuevas.** `.prettierignore` deja las respuestas
  capturadas de `packages/farmacias/testdata/` tal cual.
- **Tamaño:** unas 1.420 líneas escritas a mano. `data/` (municipios del INE y provincias) es generado.
- **Despliegue:** como Renfe y ALSA, conviene una región europea para las funciones. Algunas webs de colegios pueden
  rechazar peticiones desde centros de datos: en ese caso la herramienta devuelve el error de la fuente. El límite de
  una petición por segundo y la caché van en memoria de cada instancia, no se comparten entre funciones.
- **Limitaciones:** 34 provincias solo dan el enlace oficial hasta que entre #PR_B y los siguientes; Barcelona y Lugo
  no se podrán leer sin un acuerdo con su colegio (rechazan las consultas automáticas o piden captcha).

## Agent assistance

Claude Code (Claude Opus 5.5) escribió el port, las pruebas, la integración en la web y la escena, e hizo la
comparación con la CLI y la prueba en vivo. Las revisiones de correctitud las hizo Claude Sonnet 5.5 en un contexto
nuevo, y la de simplicidad, Ponytail Review; sus hallazgos se aplicaron.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_017MH5yBP5o1DZ8eyaqEcgWU
