<!-- claude-projects-attribution: {"github_login":"adriaansaeez"} -->
_Requested by **Adrián** · [project thread](https://claude.ai/code/project/chan_014HvYMo8qzk6DJoC8SNPrWe?thread=cmsg_014HvYMo8qzk6DJoC8SNPrWeKzrz1ArHDUYrvqwvLCGX6K)_

> Depende de #344: hasta que entre, el diff incluye también sus commits. Lo propio de este PR es el último commit.

## Change

Segunda parte del servidor MCP de farmacias, separada de #344 como se pidió en su revisión. Suma 7 provincias (25 en
total) con los adaptadores de farmacias-cli que faltaban por portar, cada uno con su test:

- `madrid`: datos abiertos del Ayuntamiento para la capital (CC BY 4.0) y el buscador del Colegio para el resto de la
  Comunidad, solo hoy. De madrugada salen también las guardias que empezaron ayer y siguen abiertas, y una farmacia de
  guardia dos días seguidos, que el Colegio publica como un solo turno.
- `castellon`: datos abiertos de la Diputación (CC BY) para hoy y el buscador del Colegio para otras fechas o si el
  fichero todavía es el de ayer. Una fila sin fecha no se da como de hoy.
- `alava`, `alicante`, `cantabria`, `murcia` y `pontevedra`: las webs de sus colegios.

Como en #344, nada vacío se presenta como «ninguna de guardia»: Murcia en otra fecha responde con el enlace oficial si
no encuentra el municipio o si los calendarios no llegan a esa fecha, y lo mismo Madrid fuera de la capital en un día
que no es hoy. Castelló de la Plana, Ares del Maestrat y Fuente Álamo de Murcia se relacionan con el nombre que usa su
fuente.

## Verification

| Comprobación                                      | Resultado                                                     |
| ------------------------------------------------- | ------------------------------------------------------------- |
| `pnpm lint`, `pnpm knip`                          | ✅                                                            |
| `pnpm typecheck`                                  | ✅                                                            |
| `pnpm test`                                       | ✅ 239 de 240 (26 en `port.test.ts`); el que falla, ver abajo |
| `pnpm build`, `pnpm format:check`                 | ✅                                                            |

`tests/mcp-get.test.ts` falla igual en `main` en el mismo equipo: depende de la red.

**Tests:** los siete adaptadores con respuestas reales del 15 y 17/12/2026, las mismas que usa farmacias-cli, con los
nombres de los titulares cambiados por «FARMACIA n». Además: Madrid de madrugada y con una guardia de dos días,
Castellón con el fichero de ayer, el calendario de Murcia para otra fecha, el aviso cuando las guardias de anoche no se
pueden leer, y Murcia y Madrid sin datos para esa fecha, que dan el enlace oficial.

**Contra las webs reales:** Madrid (capital, Getafe, Alcalá, Aranjuez), Murcia, Vitoria, Elche, Santander, Vigo y
Castellón se probaron en vivo el 17/12/2026 con el port y con la CLI. Los cambios posteriores no se han vuelto a probar
en vivo.

**Revisión independiente:** Claude Code con Sonnet 5.5 en un contexto nuevo, con las Code Review Rules de `AGENTS.md`.
Encontró tres fallos, corregidos con test: nombres de titulares que quedaban en la captura de Cantabria, una lista
vacía para Getafe en un día pasado y Murcia en otra fecha sin datos que daba 0 farmacias.

## Impact

- `provincias` pasa a decir `lee_turnos: true` en 25 provincias, y la ficha del catálogo, 25 en vez de 18.
- **Sin dependencias nuevas.** Unas 940 líneas escritas a mano, sin contar las capturas de `testdata/`.

## Agent assistance

Claude Code (Claude Opus 5.5) escribió los adaptadores y los tests. La revisión de correctitud la hizo Claude Sonnet
5.5 en un contexto nuevo.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_017MH5yBP5o1DZ8eyaqEcgWU
