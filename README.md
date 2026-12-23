# arizona-pipeline

Repo público solo con los flujos de GitHub Actions de la plataforma: en un repo público los minutos de Actions son gratis y sin límite (runners estándar), así que **toda acción nueva va aquí**, nunca en los repos privados. No contiene datos ni código del proyecto: clona los repos privados con un token, corre lo que haga falta y guarda los resultados allí.

| Flujo | Cuándo | Qué hace |
|---|---|---|
| `actualizar.yml` | día 5 de cada mes y a mano (opciones: `todo`, `tiempos`, `parcelas`: solo parcelas de Maricopa, Pinal y Pima, año de construcción y teselas, sin tiempos de viaje; `anio`: solo rehacer la capa de año de construcción con lo ya descargado; `cargadores`: solo las estaciones de carga y combustibles alternativos) | Corre `pipeline/correr_pasos.py` (todos los pasos de datos y, después, los tiempos de viaje); guarda crudos en `arizona-datos` y publica lo procesado en la página. Instala `pymupdf` para releer los PDF de zonificación de Coolidge. |
| `mohave_anio.yml` | a mano (se relanza sola por tandas de ~2 h hasta terminar) | Consulta parcela por parcela la API pública del buscador del Assessor de Mohave para sacar el año de construcción (~49 h); guarda en `arizona-datos` y publica el avance en la página. Se detiene si la API falla. |
| `yuma_anio.yml` | a mano (se relanza sola por tandas de ~2 h hasta terminar) | Consulta cuenta por cuenta el buscador público del Assessor de Yuma (EagleWeb) para sacar el año de construcción (~29 h); guarda en `arizona-datos` y publica el avance en la página. Se detiene si el sitio falla. |
| `eagleweb_anio.yml` | a mano, con el condado (apache, lapaz, coconino o gila); se relanza sola por tandas de ~2 h hasta terminar | Recorre las cuentas del buscador público del Assessor (EagleWeb) de Apache, La Paz, Coconino o Gila para sacar el año de construcción; guarda en `arizona-datos` y publica el avance en la página. Se detiene si el sitio falla. |
| `realware_anio.yml` | a mano, con el condado (cochise o greenlee); se relanza sola por tandas de ~2 h hasta terminar | Consulta parcela por parcela el buscador público del Assessor (RealWare) de Cochise o Greenlee para sacar el año de construcción; guarda en `arizona-datos` y publica el avance en la página. Se detiene si el sitio falla. |
| `navajo_anio.yml` | a mano (se relanza sola por tandas de ~2 h hasta terminar) | Lee el informe público de parcela del Assessor de Navajo (unas 45.700 parcelas con edificios) para sacar el año de construcción; guarda en `arizona-datos` y publica el avance en la página. |
| `graham_anio.yml` | a mano (se relanza sola por tandas de ~2 h hasta terminar) | Busca cada parcela en la página pública del Assessor de Graham y lee su informe (unas 18.800 parcelas) para sacar el año de construcción; guarda en `arizona-datos` y publica el avance en la página. |
| `terreno.yml` | 1 de septiembre y a mano | Teselas de elevación del USGS 3DEP. |
| `verificar.yml` | cada 15 minutos y a mano | Corre `pipeline/verificar.py` sobre cada commit nuevo de los PR abiertos y de `main` de la página, y marca el resultado como estado «Verificar (repo público)» del commit. Instala `streamlit` con la versión fijada en `app/requirements.txt` de la página (sin él el visor no se arma). |

- Los registros son públicos: ningún flujo imprime la salida de los scripts. Solo se ve «paso NN/total: ok» o «commit abc1234: success»; los detalles quedan en el repo privado de datos (`fuentes/ultima_corrida_*.log`, `fuentes/verificacion/`).
- Secrets: `PUBLICAR_TOKEN` (fine-grained; Contents lectura y escritura sobre la página y `arizona-datos`, y **Commit statuses** lectura y escritura sobre la página; renovar antes de que venza), `CENSUS_API_KEY` y `NREL_API_KEY`.
- No usar runners grandes (*larger runners*): esos sí se cobran aun en repos públicos.
- GitHub apaga los flujos programados de un repo público tras 60 días sin actividad: si pasa, reactivarlos en la pestaña Actions.
