# Matriz de disponibilidad de datos (v0.1)

Consultado el 2026-12-29 en los portales de cada fuente. Se ha comprobado que responden los
enlaces de descarga de INE (población, renta, censo 2021, secciones), IECA (malla y DERA), GTFS
urbano y del Consorcio, y Geofabrik. **Solo se han descargado e inspeccionado la población del INE, SERPAVI y el GTFS del metro**
(ver cobertura); del resto, cobertura y calidad están pendientes. *Sin verificar* = no confirmado.

## Matriz

| Dato | Fuente | Nivel nativo | Vigencia | Licencia | Asignación a la zona |
|---|---|---|---|---|---|
| Población por sexo y edad quinquenal | [INE Censo Anual](https://www.ine.es/jaxiT3/files/t/es/csv_bdsc/69181.csv) (Granada) | Sección censal | 2021-2026, anual | CC BY 4.0 | Directa |
| Renta, tamaño de hogar, hogares unipersonales | [INE Atlas de renta](https://www.ine.es/jaxiT3/files/t/es/csv_bdsc/31025.csv) | Sección censal | 2015-2024, anual | CC BY 4.0 | Directa (ver avisos) |
| Vivienda: total, principal o no, tenencia; hogares | [INE Censo 2021](https://www.ine.es/censos2021/C2021_Indicadores.csv) | Sección censal | 2021, puntual | CC BY 4.0 | Directa |
| Alquiler por m² | [SERPAVI, Ministerio de Vivienda](https://cdn.mivau.gob.es/portal-web-mivau/vivienda/serpavi/2026-03_09_bd_SERPAVI_2011-2024%20-%20DEFINITIVO%20WEB_v2.xlsx) | Sección censal 2021 | 2011-2024 | Sin verificar | Directa |
| Límites de sección | [INE seccionado](https://www.ine.es/dyngs/DAB/index.htm?cid=1389) | Sección censal | 2001, 2003-2026 | CC BY 4.0 | Geometría base |
| Población en malla 250 m | [IECA](https://www.juntadeandalucia.es/datosabiertos/portal/dataset/distribucion-espacial-de-la-poblacion-en-andalucia) | Celda 250 m | 2024, anual | CC BY 4.0 | Agregación espacial |
| Centros sanitarios, educativos, farmacias | [IECA DERA, bloque 12](https://www.juntadeandalucia.es/datosabiertos/portal/dataset/datos-espaciales-de-referencia-andalucia-dera) | Punto | Fichero de abril 2026 | CC BY 4.0 | Distancia por red |
| Edificios: uso, año, nº de viviendas | [Catastro INSPIRE](https://www.catastro.hacienda.gob.es/webinspire/index.html) | Parcela | ATOM semestral | Propia, ver avisos | Agregación espacial |
| Red peatonal, comercio, equipamientos | [OSM, Geofabrik](https://download.geofabrik.de/europe/spain/andalucia.html) | Punto y línea | Diaria | ODbL | Distancia por red |
| Bus urbano | [GTFS](http://movilidadgranada.org/gtfs/gtfs.zip) / [NAP](https://nap.transportes.gob.es) | Parada y horario | Dic. 2026 | Directo: sin verificar; NAP: atribución | Distancia por red |
| Bus interurbano | [GTFS CTAN](https://api.ctan.es/v1/datos/UNIFICADO/gtfs.zip) (toda Andalucía) | Parada y horario | Diaria | Citar portal y fecha | Distancia por red |
| Metro | [GTFS en NAP](https://nap.transportes.gob.es) (requiere registro) | Parada y horario | 26-10-2026 a 20-03-2027 | Atribución | Distancia por red |
| Temperatura de superficie | [Landsat 8/9](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature) | 30 m (nativo 100 m) | 16 días por satélite | Sin verificar | Estadística zonal |
| Cobertura del suelo, arbolado urbano | Copernicus Urban Atlas (ES501L3) | Polígono | 2018 y 2021 | Sin verificar | Estadística zonal |
| Arbolado e impermeabilidad | [Copernicus HRL](https://land.copernicus.eu) | 10 m | Hasta 2024 (impermeabilidad) | Sin verificar | Estadística zonal |
| Zonas verdes | REDIAM 2022 (descarga sin verificar) | Polígono | LiDAR 2020-21 | CC BY 4.0 | Distancia por red / área |
| Inundabilidad | [MITECO SNCZI](https://www.miteco.gob.es/es/cartografia-y-sig/ide/descargas/agua/zi-lamina.html) | Polígono | Junio 2026 | Libre con atribución | Intersección |
| Calidad del aire | [REDIAM / Junta](https://www.juntadeandalucia.es/medioambiente/atmosfera/informes_siva/jun21/ngr210620.htm) | Estación | Serie 2001-2024 | Sin verificar | Solo contexto |
| Ruido | [SICA / MITECO](https://www.miteco.gob.es/es/cartografia-y-sig/ide/descargas/calidad-y-evaluacion-ambiental/mer.html) | Polígono | Fase 3 (2021) | Sin verificar | Sin decidir |
| Meteorología | [AEMET OpenData](https://opendata.aemet.es) (requiere clave) | Estación | Continua | Atribución | Solo contexto |
| Distritos y ámbitos de asociaciones vecinales (solo Granada) | [GeoGranada](https://www.granada.org/intranet/idegeogr.nsf/v/aavv-20230101) | Polígono; de momento solo plano PDF | Enero 2023 | Sin verificar | Sin decidir |

## Cobertura comprobada: población 2026 por sección

Tabla INE 69181. En Granada capital, las 180 secciones suman exactamente el total municipal
(240.445); otras 6 aparecen sin dato en 2026.

| Municipio | Población | Secciones | Habitantes por sección |
|---|---:|---:|---:|
| Granada | 240.445 | 180 | 695-2.690 |
| Armilla | 25.386 | 16 | 703-2.139 |
| Las Gabias | 24.102 | 14 | 871-2.415 |
| Maracena | 22.359 | 14 | 834-2.375 |
| Atarfe | 21.339 | 12 | 1.136-2.544 |
| La Zubia | 20.571 | 11 | 1.013-2.466 |
| Albolote | 19.960 | 10 | 1.211-3.195 |
| Churriana de la Vega | 17.031 | 10 | 969-2.448 |
| Ogíjares | 15.302 | 10 | 727-2.565 |
| Huétor Vega | 12.256 | 6 | 1.553-2.381 |
| Peligros | 11.778 | 7 | 886-2.180 |
| Cenes de la Vega | 8.236 | 5 | 1.116-2.378 |
| Pulianas | 5.737 | 3 | 1.875-1.961 |

En total, 298 secciones.

## Cobertura comprobada: alquiler 2024

SERPAVI usa las secciones de 2021 (294 en el piloto, las mismas que el INE ese año). Tienen
mediana publicada 272 en vivienda colectiva, 115 en unifamiliar y 283 en alguna de las dos.
Frente a las 298 secciones de 2026 hay 10 códigos nuevos sin dato y 6 que desaparecen: hace falta la
tabla de correspondencia. Procede de datos fiscales de inmuebles alquilados como vivienda habitual.

No se ha encontrado precio de compraventa abierto por debajo del municipio.

## Comprobado: GTFS del metro

Una línea (Albolote-Armilla) con 26 paradas, con coordenadas y horarios. Cada parada tiene un único
identificador para los dos sentidos. De lunes a jueves, entre 7:00 y 9:00, salen 34-37 expediciones
por parada sumando ambos. Los viernes tienen calendario propio.

## Conclusiones

1. **La sección censal es viable como unidad base**: la población por sección está comprobada en el
   fichero; renta y vivienda, solo según la documentación del INE.
2. **La accesibilidad puede calcularse desde puntos y red**, y ponderarse por población con la
   malla de 250 m. No depende del nivel administrativo.
3. **Clima y aire no permiten comparar barrios con estaciones.** El calor intraurbano solo es
   abordable como temperatura de *superficie* (Landsat), que no es temperatura del aire.
4. **Ruido queda fuera** hasta comprobar que existe una capa utilizable para Granada.
5. **No hay capa de barrios oficial.** GeoGranada publica un plano PDF (fechado el 01-01-2023) con
   8 distritos y 32 ámbitos de asociaciones de vecinos, en UTM ED50. Son muy desiguales (el
   distrito Zaidín es un único ámbito) y no equivalen a barrios oficiales. Para el resto de
   municipios no se encontró nada.
6. **Los distritos censales del INE no son los municipales:** en Granada capital hay 9 códigos de
   distrito con población en 2026 frente a 8 distritos municipales.

## Avisos para el diseño

- **Renta heredada:** en secciones de menos de 100 habitantes el INE asigna la renta media del
  distrito o municipio ([metodología](https://www.ine.es/metodologia/metodologia_adrh.pdf)).
  Hay que marcarlo, no presentarlo como dato de la sección.
- **Las secciones cambian cada año:** cada dato se cruza con la geometría de su año. Comparar 2021,
  2024 y 2026 exige una tabla de correspondencia.
- **Censo 2021:** el INE marca como provisionales parte de los datos de vivienda por sección.
- **Malla IECA:** por secreto estadístico los totales protegidos valen 2; afecta a ponderar con ella.
- **Catastro:** un "edificio" INSPIRE agrega toda la parcela: el año es un rango (unidad más antigua
  a más nueva) y el uso es el dominante por superficie. La
  [licencia](https://www.catastro.hacienda.gob.es/webinspire/documentos/Licencia.pdf) no permite
  redistribuir los originales sin transformar.
- **ODbL:** exige atribución y las bases de datos derivadas que se publiquen siguen siendo ODbL.
- **Completitud de OSM** en Granada: sin verificar. Para sanidad y educación usar DERA.

## Pendiente

- Conseguir de GeoGranada la capa vectorial (Shapefile) de ámbitos vecinales; con el PDF no basta.
- Descargar las fuentes principales y medir cobertura en los 13 municipios.
- Confirmar las licencias marcadas como sin verificar.
