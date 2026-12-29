# Catálogo de indicadores (v0.1)

Acordado el 2026-12-29. Unidad: sección censal. Fuentes y licencias en
[data_availability.md](data_availability.md).

**Prioridades del primer usuario:** precio, cercanía al centro y conexión por transporte, moviéndose
sobre todo a pie. El coche queda para más adelante.

## Campos

- **Uso:** `H` entra en el índice de habitabilidad y puede usarse en afinidad; `A` solo en afinidad
  o filtros; `C` se muestra y no puntúa.
- **Sentido:** `-` menos es mejor, `+` más es mejor, `usuario` lo decide quien busca, `—` ninguno.
- **Modo:** `pie` o `TP` (transporte público). Se añadirá `coche` sin cambiar el resto.
- **Asignación:** `directa`; `red` (distancia sobre la red desde las celdas de 250 m de la sección,
  ponderada por población); `zonal` (estadística sobre el polígono); `agregada` (suma de parcelas o
  puntos).
- **Confianza:** prevista. `alta` dato directo comprobado en el fichero; `media` directo sin
  comprobar o calculado; `baja` aproximación o completitud dudosa. Cada valor podrá bajarla.
- **Fase:** `1` primera versión; `2` después.

## Primera versión (fase 1)

| Id | Indicador | Uso | Sentido | Modo | Fuente y fecha | Nivel nativo | Asignación | Confianza |
|---|---|---|---|---|---|---|---|---|
| P1 | Alquiler mediano de vivienda colectiva, €/m²·mes | A | - | — | SERPAVI, 2024 | Sección 2021 | directa | alta |
| P2 | Alquiler mediano de vivienda unifamiliar, €/m²·mes | A | - | — | SERPAVI, 2024 | Sección 2021 | directa | alta |
| 10 | Distancia al centro por la red viaria | A | usuario | pie | OSM, fecha de descarga | Red | red | media |
| 8 | Distancia a la parada más cercana | H | - | pie | GTFS y OSM, fecha de descarga | Parada | red | media |
| 9 | Expediciones por hora en las paradas accesibles | H | + | TP | GTFS, fecha de descarga | Parada | agregada | media |

- **P1 y P2** no se mezclan ni se rellenan: sin dato publicado (menos de 10 viviendas alquiladas),
  el valor queda vacío. Nunca se sustituye por el del municipio.
- **10, centro (criterio acordado):** un único punto, Puerta Real, para los 13 municipios. Es una
  distancia, no un tiempo. En fase 2 pasa a minutos en transporte público.
- **8 y 9 (criterios acordados):** parada accesible a menos de 500 m andando; laborable de 7:00 a
  9:00. Se usan los GTFS de bus urbano,
  interurbano y metro. En 9 se suman los dos sentidos, y «laborable» es un martes sin festivo.

## Fase 2

| Id | Indicador | Uso | Sentido | Modo | Fuente y fecha | Nivel nativo | Asignación | Confianza |
|---|---|---|---|---|---|---|---|---|
| 1 | Distancia a centro de salud | H | - | pie | DERA, abr. 2026 | Punto | red | media |
| 2 | Distancia a farmacia | H | - | pie | DERA, abr. 2026 | Punto | red | media |
| 3 | Distancia a colegio | H | - | pie | DERA, abr. 2026 | Punto | red | media |
| 4 | Distancia a tienda de alimentación | H | - | pie | OSM, fecha de descarga | Punto | red | baja |
| 5 | Distancia a zona verde | H | - | pie | REDIAM 2022 u OSM | Polígono | red | baja |
| 6 | Comercios a menos de 15 min | H | + | pie | OSM, fecha de descarga | Punto | red | baja |
| 7 | Equipamientos a menos de 15 min | H | + | pie | DERA y OSM | Punto | red | media |
| 11 | Temperatura de superficie en verano | H | - | — | Landsat, verano por fijar | 100 m | zonal | media |
| 12 | % de superficie arbolada | H | + | — | Copernicus, año por fijar | 10 m | zonal | media |
| 13 | % de población en zona inundable | H | - | — | SNCZI 2026 y malla IECA 2024 | Polígono | zonal | media |
| 14 | Densidad de población | A | usuario | — | INE, 2026 | Sección | directa | alta |
| 15 | % de 65 años o más | A | usuario | — | INE, 2026 | Sección | directa | alta |
| 16 | % de menores de 16 años | A | usuario | — | INE, 2026 | Sección | directa | media |
| 17 | % de hogares unipersonales | C | — | — | INE Atlas de renta, 2024 | Sección | directa | media |
| 18 | Año típico de construcción | C | — | — | Catastro, semestral | Parcela | agregada | baja |
| 19 | % de vivienda principal | C | — | — | Censo 2021 | Sección | directa | media |
| 20 | % de vivienda en alquiler | C | — | — | Censo 2021 | Sección | directa | media |
| 21 | % de uso residencial | C | — | — | Catastro, semestral | Parcela | agregada | baja |
| 22 | Renta media | C | — | — | INE Atlas de renta, 2024 | Sección | directa | media |

El INE publica edades por grupos quinquenales: el indicador 16 (menores de 16) puede tener que
pasar a menores de 15.

## Fuera

- **Precio de compraventa:** no se ha encontrado fuente abierta por debajo del municipio.
- **Ruido y calidad del aire:** sin datos utilizables por zona.
