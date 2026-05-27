# Hallazgos del análisis (Etapa 5)

Documentamos los resultados de las 15 consultas analíticas que corrimos sobre los datos de `recent_changes_raw` (enriquecidos con `data/static/wikis.csv` cuando aplica). El job principal está en `spark/jobs/etapa5_queries.py` y el script con las consultas de pandas está en `scripts/visualize_results.py`.

Las cifras de este documento corresponden a la última corrida sobre la base con eventos acumulados del stream. Para reproducirlas:

```bash
bash scripts/run_etapa5_queries.sh
python3 scripts/visualize_etapa5.py
python3 scripts/visualize_results.py
```

## Resumen ejecutivo

| Hallazgo principal | Por qué importa |
|---|---|
| Casi todo el tráfico viene de muy pocas wikis: **80% del tráfico se concentra en menos del 5% de las wikis** | Una estrategia de moderación enfocada en el top cubre casi todo el impacto |
| **El stream NO está dominado por Wikipedia**: la familia `commons` (Wikimedia Commons, imágenes) por sí sola supera a las 29 Wikipedias juntas | Hay que cuidar de no asumir que "Wikimedia = Wikipedia" en análisis posteriores |
| **Aproximadamente 60% de los eventos son bots**. Algunos bots solos generan ~20% del stream entero (SuperGrey-bot) | Cualquier métrica "humana" tiene que excluir bots explícitamente |
| **Hay 8 wikis con ≥ 90% de actividad bot**: zhwikisource, cewiki, enwikinews, urwiki entre otras | Lista lista para auditoría o para excluir de comparaciones humanas |
| **El catálogo estático cubre ~62% del tráfico**; el 38% restante son wikis pequeñas no catalogadas | Tenemos espacio para mejorar la cobertura del enriquecimiento |
| Geográficamente, **Russia, Hungría, Italia, Rumania y Vietnam** lideran la actividad humana identificable | El stream tiene fuerte componente europeo y de Europa del Este |
| Los **edits y las categorizaciones** dominan ampliamente el tipo de cambio (juntos pasan del 90%); `log` y `new` son minoría | Para análisis de "edición real" hay que filtrar `categorize` |

---

## Volumen y concentración

### 1. Top wikis enriquecidas

**Qué pregunta:** ¿En qué wikis se concentra el tráfico y de qué tipo de comunidad son?

`commonswiki` lidera por mucho (cerca de 2,600 eventos en una sola ventana, con ~55% bots). En segundo lugar aparece `zhwikisource` (Wikisource chino, 100% bots, casi 1,400 eventos en una corrida de digitalización masiva). `enwiki` aparece tercero pero con solo 7% bots, es de las más humanas del top. Otras wikis grandes como `wikidatawiki` muestran que la comunidad de Wikidata es muy humana también (solo ~9% bots).

**Por qué importa:** las wikis con más volumen no son siempre las más relevantes para análisis de comunidad humana. Hay que ver el detalle bot/humano para no confundir actividad automatizada con engagement real.

![](charts_etapa5/q1_top_wikis.png)

### 2. Curva de Pareto del tráfico

**Qué pregunta:** ¿Cuál es el porcentaje de wikis que concentra el 80% del tráfico?

La distribución es mucho más extrema que la regla 80/20 tradicional:
- El **50% del tráfico** lo concentran solo 2 wikis (menos del 1% del total).
- El **80% del tráfico** lo concentran 9 wikis (alrededor del 4%).
- Las restantes ~200 wikis juntas aportan apenas el 20%.

**Por qué importa:** justifica concentrar recursos de moderación y monitoreo en las wikis del cuartil superior. También advierte que cualquier estadística "promedio por wiki" sin pesar por volumen distorsiona mucho.

![](charts_etapa5/q2_pareto.png)

### 3. Distribución por tipo de cambio

**Qué pregunta:** ¿Qué tipos de cambio dominan el stream?

Resultados de la corrida:

| Tipo de cambio | Eventos | % aproximado |
|---|---|---|
| edit | 2,063 | 50% |
| categorize | 1,748 | 42% |
| new | 224 | 5% |
| log | 114 | 3% |

`edit` y `categorize` se reparten más del 90% del tráfico. Las páginas nuevas (`new`) y los eventos administrativos (`log`) son minoría.

**Por qué importa:** para cualquier métrica de "edición real" hay que filtrar `categorize`, porque MediaWiki dispara un evento `categorize` separado cada vez que una página entra o sale de una categoría, lo que infla las cifras de actividad si se cuentan todos los eventos por igual.

![](../spark/output/charts/02_change_types.png)

### 4. Distribución por familia de proyecto

**Qué pregunta:** ¿Cómo se distribuye la actividad entre las distintas familias de Wikimedia (Wikipedia, Commons, Wikidata, Wikisource, etc.)?

| Familia | Eventos | Wikis distintas | % bots |
|---|---|---|---|
| `commons` | ~2,600 | 1 (commonswiki) | 55% |
| `unknown` (no catalogadas) | ~2,500 | 56 wikis | 86% |
| `wikipedia` | ~1,100 | 29 wikis | 15% |
| `wikidata` | ~376 | 1 (wikidatawiki) | 19% |
| `wikispecies`, `meta`, `mediawiki` | < 10 c/u | 1 cada una | 0% |

Dos cosas resaltan: `commons` por sí solo es la familia más activa (un único wiki supera a las 29 Wikipedias), y la cola larga de wikis no catalogadas representa casi tanto como Wikipedia.

**Por qué importa:** el stream no es "Wikipedia-céntrico" como uno pensaría. Cualquier producto que analice solo Wikipedia se pierde más de la mitad del tráfico.

![](charts_etapa5/q5_project_family.png)

### 5. Distribución geográfica por país (mapa)

**Qué pregunta:** ¿De qué países viene la actividad humana del stream?

Resultados sobre 24 países identificables (excluyendo proyectos globales y wikis sin catalogar):

| País | Eventos | Notas |
|---|---|---|
| Russia | 973 | ~29% bots, el resto humano |
| Hungary | 523 | 77% bots, fuerte automatización |
| Italy | 493 | solo 12% bots |
| Romania | 339 | casi todo humano |
| Vietnam | 320 | 27% bots |
| Netherlands | 313 | 33% bots |
| Japan | 248 | 11% bots |
| Israel | 247 | 8% bots |
| Poland | 242 | 2% bots, casi todo humano |
| Korea | 224 | 7% bots |

**Por qué importa:** el stream tiene fuerte componente europeo (varios países del este y centro de Europa entre los líderes) y refleja qué comunidades lingüísticas están más activas en ese momento. El mapa permite visualizar de un vistazo qué regiones están "calientes".

![](charts_etapa5/q7_map_countries.png)

### 6. Concentración de usuarios y páginas (HHI)

**Qué pregunta:** ¿La actividad de cada wiki la generan pocos usuarios concentrados o muchos repartidos?

Esta consulta calcula el índice **Herfindahl-Hirschman (HHI)** para usuarios y para páginas dentro de cada wiki. HHI cercano a 1 = un solo usuario/página concentra todo; HHI cercano a 0 = actividad muy repartida.

> Nota: en la corrida actual el CSV de `recent_changes_raw` exportado tenía algunos problemas de parsing (comillas escapadas en el campo `comment`), lo que afectó parcialmente los conteos en wikis pequeñas. La consulta es conceptualmente correcta y para la próxima corrida usaremos un export más limpio.

**Por qué importa:** una wiki con HHI muy alto significa que la actividad la genera un solo bot o un solo usuario muy prolífico, no una comunidad. Sirve para distinguir "wikis vivas" de "wikis dependientes de un único actor".

![](../spark/output/charts/08_user_page_concentration.png)

---

## Actividad humana vs automatizada

### 7. Bots vs humanos por wiki

**Qué pregunta:** ¿En qué wikis hay balance entre humano y bot, y en cuáles uno domina?

Resultados de la corrida en las wikis del top:

| Wiki | Total | Bots | Humanos | % bots |
|---|---|---|---|---|
| commonswiki | 1,357 | 810 | 547 | 60% |
| zhwikisource | 1,041 | 1,041 | 0 | 100% |
| wikidatawiki | 593 | 56 | 537 | 9% |
| enwiki | 390 | 33 | 357 | 8% |
| cewiki | 268 | 268 | 0 | 100% |
| itwiktionary | 48 | 48 | 0 | 100% |
| eswiki | 44 | 13 | 31 | 30% |

**Por qué importa:** wikis como `wikidatawiki` y `enwiki` muestran una comunidad humana muy activa (>90% humano), mientras que `zhwikisource`, `cewiki` y `itwiktionary` son 100% automatizadas. Esta separación es la base para todo lo que sigue.

![](../spark/output/charts/03_bot_vs_human.png)

### 8. Wikis dominadas por bots (≥ 90%)

**Qué pregunta:** ¿Cuáles son las wikis con actividad casi 100% automatizada que valga la pena auditar?

Identificamos **8 wikis** con `bot_pct ≥ 90%` y al menos 50 eventos:

| Wiki | Eventos | Bots únicos | Posible razón |
|---|---|---|---|
| zhwikisource | 1,369 | 1 bot | digitalización automática de textos chinos |
| cewiki | 424 | 3 bots | wiki chechena con jobs de mantenimiento |
| enwikinews | 152 | 2 bots | bots de archivado de noticias |
| urwiki | 113 | 5 bots | wiki urdu con bots de plantillas |
| itwiktionary | 48 | 1 bot | importación automática de definiciones |
| (otras) | | | |

**Por qué importa:** lista directa para auditoría operativa. Para cada wiki en este grupo conviene verificar que los bots estén registrados y autorizados, y considerarlas separadamente al medir actividad humana.

![](charts_etapa5/q3_bot_anomalies.png)

### 9. Índice de automatización

**Qué pregunta:** ¿Qué combinaciones de wiki + tipo de cambio tienen más automatización significativa (combinando proporción de bots y volumen)?

Este índice multiplica el `bot_share` por `log(1 + volumen)`, de modo que una combinación con 100% de bots pero pocos eventos no salga por encima de una con 95% de bots y mucho volumen.

Top combinaciones:

| Wiki | Tipo de cambio | Eventos | % bots | Score |
|---|---|---|---|---|
| zhwikisource | categorize | 857 | 100% | 6.75 |
| commonswiki | edit | 754 | 88% | 5.85 |
| cewiki | edit | 229 | 100% | 5.44 |
| zhwikisource | new | 162 | 100% | 5.09 |
| cewiki | categorize | 39 | 100% | 3.69 |

**Por qué importa:** identifica los "puntos calientes" de automatización a nivel granular. La categorización masiva en zhwikisource es la actividad automatizada más significativa del stream en esta ventana.

![](../spark/output/charts/05_automation_index.png)

### 10. Top contribuyentes (usuarios)

**Qué pregunta:** ¿Quiénes son los usuarios más activos del período y son bots o humanos?

En la ventana de análisis:

- **#1 SuperGrey-bot** (bot, 1,369 eventos en 1 wiki) — solo este bot generó alrededor del 21% del stream entero.
- **#2 PantheraLeo1359531** (humano, 556 eventos en 1 wiki) — el humano más activo, con casi tantos eventos como los siguientes 3 bots juntos. Vale la pena verificarlo.
- **#3 a #7** son todos bots (DPLA bot, CheWikibot, SchlurcherBot, Emijrpbot, GeographBot) con entre 216 y 433 eventos cada uno.
- **#8 Doc James** (humano, 207 eventos) — editor conocido de artículos de medicina en enwiki.
- **#10 Neriah** (humano, 115 eventos en 8 wikis distintas) — único humano del top-20 que edita cross-wiki.

**Por qué importa:** identifica claramente qué cuentas hay que filtrar para análisis de actividad humana, y también detecta editores humanos prolíficos que vale la pena conocer.

![](charts_etapa5/q4_top_users.png)

---

## Patrones y anomalías

### 11. Heatmap wiki × tipo de cambio

**Qué pregunta:** ¿Qué patrones de actividad tiene cada wiki por tipo de cambio?

El heatmap muestra una matriz donde cada celda es la cantidad de eventos de un tipo dado en una wiki dada. Resultados destacados:

| Wiki | categorize | edit | log | new |
|---|---|---|---|---|
| commonswiki | 544 | 754 | 46 | 13 |
| zhwikisource | 857 | 12 | 10 | 162 |
| wikidatawiki | 0 | 578 | 8 | 7 |
| enwiki | 124 | 233 | 25 | 8 |
| cewiki | 39 | 229 | 0 | 0 |

Cada wiki tiene su "huella": `wikidatawiki` es casi puro `edit`, `zhwikisource` es puro `categorize` y `new` (digitalización), `commonswiki` mezcla `categorize` y `edit`, `enwiki` se reparte entre los cuatro tipos.

**Por qué importa:** muestra que cada wiki tiene un perfil de actividad distinto. No se puede aplicar la misma lógica de análisis a todas.

![](../spark/output/charts/04_heatmap.png)

### 12. Diversidad por entropía (Shannon)

**Qué pregunta:** ¿Qué wikis tienen actividad más diversa entre tipos de cambio vs concentrada en un solo tipo?

Calculamos la entropía de Shannon sobre la distribución de tipos de cambio dentro de cada wiki, normalizada al máximo posible. Cerca de 1 significa actividad muy repartida; cerca de 0 significa que un solo tipo domina.

Top wikis por entropía:

| Wiki | Total eventos | Entropía normalizada | Tipos distintos | Tipo dominante |
|---|---|---|---|---|
| huwiki | 11 | 0.85 | 3 | categorize (45%) |
| itwiktionary | 48 | 0.81 | 2 | categorize (75%) |
| zhwiki | 17 | 0.79 | 3 | categorize (53%) |
| arwiki | 37 | 0.77 | 3 | edit (57%) |
| dewiki | 25 | 0.76 | 4 | edit (48%) |
| jawiki | 14 | 0.76 | 3 | edit (64%) |
| frwiki | 26 | 0.70 | 3 | edit (65%) |

**Por qué importa:** las wikis con entropía alta tienen una comunidad que realiza distintos tipos de actividades (editar, crear, categorizar, registros). Las wikis con entropía baja están dominadas por un único tipo, lo que sugiere que su actividad es más rutinaria o automatizada.

![](../spark/output/charts/06_change_type_entropy.png)

### 13. Picos anómalos por hora (z-score)

**Qué pregunta:** ¿En qué horas tuvo cada wiki una actividad inusualmente alta?

Esta consulta calcula la media y desviación estándar de eventos por hora dentro de cada wiki, y luego saca el z-score de cada hora individual. Un z-score alto significa que esa hora fue significativamente más activa que el promedio de esa wiki.

> Nota sobre la ventana actual: como solo capturamos eventos en una sola hora del día, los z-scores quedaron en 0 (no hay variación temporal). El script lo detectó automáticamente y mostró el top por volumen como respaldo. Para la próxima corrida vamos a dejar el productor corriendo varias horas para tener verdadera detección de picos.

**Por qué importa:** una vez con más historia, esta consulta podría detectar, por ejemplo, picos de edición en una wiki por algún evento noticioso, o ráfagas inusuales de bots que podrían indicar abuso.

![](../spark/output/charts/07_activity_anomalies.png)

### 14. Señales de reversión y vandalismo

**Qué pregunta:** ¿En qué wikis hay más comentarios que sugieren rollbacks, deshacer cambios o vandalismo?

Esta consulta usa expresiones regulares sobre el campo `comment` de cada evento, buscando palabras como `revert`, `rollback`, `undo`, `vandal`, `spam`, así como sus equivalentes en español (`deshacer`, `revertir`, `vandalismo`).

> Nota: en la corrida actual el CSV de `recent_changes_raw` que usó esta consulta tuvo problemas de parsing con las comillas escapadas en los comentarios, lo que dejó muchos rates en 0. La consulta es válida; en la próxima corrida usaremos un export con escape correcto para obtener cifras representativas.

**Por qué importa:** las wikis con tasas altas de reversión suelen ser las que más sufren de ediciones de baja calidad o vandalismo, y son candidatas naturales para enfocar moderación.

![](../spark/output/charts/09_revert_vandalism_signals.png)

---

## Meta

### 15. Cobertura del enriquecimiento estático

**Qué pregunta:** ¿Qué porcentaje del stream está mapeado en nuestro catálogo estático de wikis?

| Coverage | Eventos | Wikis distintas | % del total |
|---|---|---|---|
| `enriched` | ~4,100 | 34 | 62% |
| `unmapped` | ~2,500 | 56 | 38% |

El catálogo cubre la cabeza del stream (las wikis grandes están listadas), pero queda una cola larga de 56 wikis pequeñas que aportan colectivamente el 38% del tráfico.

**Por qué importa:** confirma que el enriquecimiento es útil para la mayoría del análisis, pero también identifica una oportunidad de mejora: si quisiéramos cobertura cercana al 100%, habría que mantener el catálogo de forma automatizada (sincronizándolo con la API de stats de Wikimedia).

![](charts_etapa5/q6_coverage.png)

---

## Trazabilidad del dato

Cada una de estas 15 consultas se alimenta de datos que pasaron por las 4 capas del pipeline: Wikimedia → Kafka → Cassandra → Spark. Si quieres ver el recorrido completo de un evento concreto, consulta [docs/etapa5_lifecycle.md](etapa5_lifecycle.md).
