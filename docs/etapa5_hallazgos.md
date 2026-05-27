# Hallazgos del análisis (Etapa 5)

Documentamos los resultados de las 15 consultas analíticas que corrimos sobre los datos de `recent_changes_raw` (enriquecidos con `data/static/wikis.csv` cuando aplica). El job principal está en `spark/jobs/etapa5_queries.py` y el script con las consultas de pandas está en `scripts/visualize_results.py`.

Las cifras de este documento corresponden a la última corrida del **2026-05-27** sobre **127,268 eventos** capturados del stream (244 wikis distintas). Las consultas de Ricardo (las que leen del CSV exportado) trabajan sobre un snapshot algo más pequeño (~89,585 eventos crudos / ~8,600 eventos del agregado) porque se generaron de un export local hecho en un momento puntual.

Para reproducirlas:

```bash
bash scripts/run_etapa5_queries.sh
python3 scripts/visualize_etapa5.py
python3 scripts/visualize_results.py
```

## Resumen ejecutivo

| Hallazgo principal | Por qué importa |
|---|---|
| El tráfico está extremadamente concentrado: **80% de los eventos viene de solo 10 wikis** (4% del total de 244) | Una estrategia de moderación enfocada en el top cubre casi todo el impacto |
| El stream NO está dominado por Wikipedia: **`commonswiki` por sí solo genera 44,951 eventos** (35% del total), más que las 31 Wikipedias juntas (~32,000) | Cualquier análisis basado solo en Wikipedia se pierde más de la mitad del stream |
| **Aproximadamente 41% del stream son bots** (52,476 eventos). Algunos bots solos generan miles de eventos cada uno | Cualquier métrica "humana" tiene que excluir bots explícitamente |
| **11 wikis tienen ≥ 90% de actividad bot** (cewiki, itwiktionary, urwiki, enwikinews, etc.) | Lista lista para auditoría o para excluir de comparaciones humanas |
| **El catálogo estático cubre el 84% del tráfico** (97,419 de 115,881 eventos enriquecidos en 39 wikis); el 16% restante son wikis pequeñas no catalogadas | El enriquecimiento es de alto valor; la cola larga es pequeña |
| Geográficamente, **Russia, Italia, Hungría, Polonia y Rumania** lideran la actividad humana identificable | El stream tiene fuerte componente europeo, especialmente del este y centro de Europa |
| Los **edits** son el tipo de cambio más común (5,540 eventos en el snapshot de Ricardo, ~60%), seguidos de `categorize` (2,765, ~30%) | Para análisis de "edición real" hay que distinguir edit de categorize |

---

## Volumen y concentración

### 1. Top wikis enriquecidas

**Qué pregunta:** ¿En qué wikis se concentra el tráfico y de qué tipo de comunidad son?

Top 10 de la corrida actual:

| Wiki | Idioma / País | Familia | Eventos | % bots | Usuarios únicos |
|---|---|---|---|---|---|
| commonswiki | mul / Global | commons | 44,951 | 39.8% | 549 |
| wikidatawiki | mul / Global | wikidata | 17,987 | 36.3% | 755 |
| enwiki | en / Global | wikipedia | 13,860 | 10.3% | 2,512 |
| zhwikisource | unknown / unknown | unknown | 5,549 | 99.8% | 3 |
| frwiki | fr / Global | wikipedia | 2,571 | 7.0% | 387 |
| cewiki | unknown / unknown | unknown | 1,787 | 100% | 3 |
| dewiki | de / Global | wikipedia | 1,776 | 16.2% | 433 |
| ruwiki | ru / Russia | wikipedia | 1,690 | 28.3% | 246 |
| metawiki | mul / Global | meta | 1,630 | 93.6% | 53 |

**Lectura:** Wikimedia Commons domina, seguido por Wikidata. Las tres más grandes (commons, wikidata, enwiki) juntas son ~60% del tráfico. La comunidad de `enwiki` es la más diversa con 2,512 usuarios únicos. `zhwikisource` y `cewiki` tienen muchísimos eventos pero solo 3 cuentas activas — pura automatización.

![](charts_etapa5/q1_top_wikis.png)

### 2. Curva de Pareto del tráfico

**Qué pregunta:** ¿Qué porcentaje de wikis concentra el 80% del tráfico?

La distribución es extremadamente concentrada:
- El **50% del tráfico** lo concentran solo **2 wikis** (commonswiki + wikidatawiki, 0.8% del total de 244 wikis).
- El **80% del tráfico** lo concentran **10 wikis** (~4% del total).
- Las restantes 234 wikis juntas aportan apenas el 20%.

**Lectura:** Distribución de cola larga mucho más extrema que la regla 80/20 clásica. Justifica concentrar recursos de monitoreo en menos de 15 wikis.

![](charts_etapa5/q2_pareto.png)

### 3. Distribución por tipo de cambio

**Qué pregunta:** ¿Qué tipos de cambio dominan el stream?

Sobre el snapshot que usa Ricardo:

| Tipo de cambio | Eventos | % aproximado |
|---|---|---|
| edit | 5,540 | 62% |
| categorize | 2,765 | 31% |
| log | 416 | 5% |
| new | 309 | 3% |

**Lectura:** `edit` y `categorize` se reparten más del 90% del tráfico. Las páginas nuevas (`new`) y los eventos administrativos (`log`) son minoría. Para métricas de "edición real" hay que filtrar `categorize` porque MediaWiki dispara un evento por separado cada vez que una página cambia de categoría, lo cual infla los conteos.

![](../spark/output/charts/02_change_types.png)

### 4. Distribución por familia de proyecto

**Qué pregunta:** ¿Cómo se distribuye la actividad entre las distintas familias de Wikimedia?

| Familia | Eventos | Wikis distintas | % bots |
|---|---|---|---|
| `commons` | 44,951 | 1 (commonswiki) | 39.8% |
| `wikipedia` | 32,057 | 31 wikis | 15.8% |
| `unknown` (no catalogadas) | 18,462 | 205 wikis | 64.1% |
| `wikidata` | 17,987 | 1 (wikidatawiki) | 36.3% |
| `meta` | 1,630 | 1 (metawiki) | 93.6% |
| `incubator` | 538 | 1 | 0.4% |
| `wikispecies`, `mediawiki`, `wikisource`, `login` | < 200 c/u | 1 c/u | varía |

**Lectura:** Dos cosas resaltan: (1) `commons` solo es UNA wiki pero genera más eventos que las 31 Wikipedias juntas, y (2) la cola larga de wikis no catalogadas representa el 16% del tráfico con 205 wikis distintas (cada una con poco volumen individual).

![](charts_etapa5/q5_project_family.png)

### 5. Distribución geográfica por país (mapa)

**Qué pregunta:** ¿De qué países viene la actividad humana del stream?

Top 10 países identificables (excluyendo proyectos globales y wikis sin catalogar):

| País | Eventos | Usuarios únicos | % bots |
|---|---|---|---|
| Russia | 1,690 | 246 | 28.3% |
| Italy | 1,041 | 236 | 9.1% |
| Hungary | 907 | 43 | 79.1% |
| Poland | 534 | 116 | 7.7% |
| Romania | 496 | 24 | 3.2% |
| Netherlands | 482 | 92 | 30.9% |
| Japan | 463 | 143 | 10.6% |
| Vietnam | 459 | 44 | 36.8% |
| Israel | 452 | 91 | 4.6% |
| Turkey | 423 | 59 | 3.5% |

24 países identificables en total.

**Lectura:** Russia, Italia y Polonia destacan por tener actividad mayormente humana (>70% humano). Hungría aparece tercera en volumen pero con 79% de bots — es un caso interesante para revisar. Japón y Corea del Sur muestran comunidades pequeñas pero muy humanas.

![](charts_etapa5/q7_map_countries.png)

### 6. Concentración de usuarios y páginas (HHI)

**Qué pregunta:** ¿La actividad de cada wiki la generan pocos usuarios concentrados o muchos repartidos?

Esta consulta calcula el índice **Herfindahl-Hirschman (HHI)** para usuarios y para páginas dentro de cada wiki. HHI cercano a 1 = un solo usuario/página concentra todo; HHI cercano a 0 = actividad muy repartida.

**Lectura:** wikis donde un solo usuario o un solo bot acapara casi toda la actividad tienen HHI alto. Es útil para distinguir "wikis con comunidad real" de "wikis dependientes de un único actor". Útil como complemento de Q3 (wikis bot-dominadas).

![](../spark/output/charts/08_user_page_concentration.png)

---

## Actividad humana vs automatizada

### 7. Bots vs humanos por wiki

**Qué pregunta:** ¿En qué wikis hay balance entre humano y bot, y en cuáles uno domina?

Top wikis con su mezcla:

| Wiki | Total | Bots | Humanos | % bots |
|---|---|---|---|---|
| commonswiki | 2,703 | 1,242 | 1,461 | 46% |
| wikidatawiki | 2,582 | 959 | 1,623 | 37% |
| enwiki | 997 | 76 | 921 | 8% |
| zhwiktionary | 428 | 428 | 0 | 100% |
| enwiktionary | 215 | 0 | 215 | 0% |
| frwiki | 209 | 12 | 197 | 6% |
| ruwiki | 121 | 15 | 106 | 12% |
| dewiki | 121 | 5 | 116 | 4% |
| itwiktionary | 109 | 109 | 0 | 100% |
| cewiki | 93 | 93 | 0 | 100% |

**Lectura:** wikis como `enwiki`, `dewiki` y `enwiktionary` muestran comunidades casi 100% humanas. `zhwiktionary`, `itwiktionary` y `cewiki` son 100% automatizadas. `commonswiki` y `wikidatawiki` mantienen un balance (~40% bots) que sugiere comunidad activa con apoyo automatizado.

![](../spark/output/charts/03_bot_vs_human.png)

### 8. Wikis dominadas por bots (≥ 90%)

**Qué pregunta:** ¿Cuáles son las wikis con actividad casi 100% automatizada que valga la pena auditar?

Identificamos **11 wikis** con `bot_pct ≥ 90%` y al menos 50 eventos:

| Wiki | Eventos | Bots únicos | Bot share |
|---|---|---|---|
| cewiki | 1,787 | 3 | 100% |
| itwiktionary | 1,255 | 1 | 100% |
| urwiki | 397 | 6 | 100% |
| enwikinews | 152 | 2 | 100% |
| cywiki | 100 | 2 | 100% |
| mgwiktionary | 60 | 1 | 100% |
| zhwikisource | 5,549 | 3 | 99.8% |
| zhwiktionary | 668 | 5 | 97.8% |
| bswiki | 1,148 | 7 | 96.9% |
| ruwikiquote | 200 | 3 | 96.5% |
| metawiki | 1,630 | 53 | 93.6% |

**Lectura:** lista directa para auditoría operativa. Sirve para verificar que los bots estén registrados y autorizados, y para considerar estas wikis aparte al medir actividad humana. `zhwikisource` y `metawiki` destacan por su alto volumen.

![](charts_etapa5/q3_bot_anomalies.png)

### 9. Índice de automatización

**Qué pregunta:** ¿Qué combinaciones de wiki + tipo de cambio tienen más automatización significativa (combinando proporción de bots y volumen)?

Este índice multiplica `bot_share` por `log(1 + volumen)`, para que una combinación con 100% de bots pero pocos eventos no salga por encima de una con mucho volumen.

Top combinaciones:

| Wiki | Tipo | Eventos | % bots | Score |
|---|---|---|---|---|
| zhwiktionary | categorize | 369 | 100% | 5.91 |
| commonswiki | edit | 1,446 | 80.6% | 5.87 |
| cewiki | edit | 88 | 100% | 4.49 |
| itwiktionary | categorize | 81 | 100% | 4.41 |
| bswiki | edit | 62 | 100% | 4.14 |
| zhwiktionary | new | 59 | 100% | 4.09 |
| urwiki | edit | 31 | 100% | 3.47 |

**Lectura:** identifica los "puntos calientes" de automatización a nivel granular. La categorización masiva en `zhwiktionary` y la edición automatizada en `commonswiki` son los dos focos principales.

![](../spark/output/charts/05_automation_index.png)

### 10. Top contribuyentes (usuarios)

**Qué pregunta:** ¿Quiénes son los usuarios más activos del período y son bots o humanos?

| # | Usuario | Eventos | Wikis | Páginas únicas | ¿Bot? |
|---|---|---|---|---|---|
| 1 | SchlurcherBot | 8,328 | 6 | 8,236 | Bot |
| 2 | PantheraLeo1359531 | 7,826 | 1 | 835 | Humano |
| 3 | SuperGrey-bot | 5,538 | 1 | 1,302 | Bot |
| 4 | MS Sakib | 5,012 | 1 | 5,007 | Bot |
| 5 | 6D | 4,717 | 1 | 403 | Humano |
| 6 | Emijrpbot | 4,686 | 1 | 4,686 | Bot |
| 7 | FlickreviewR 2 | 2,103 | 1 | 432 | Bot |
| 8 | FuzzyBot | 1,354 | 1 | 1,319 | Bot |
| 9 | Goutam1962 | 1,286 | 1 | 1,286 | Humano |
| 10 | Àncilu bot | 1,255 | 1 | 316 | Bot |

**Lectura:** SchlurcherBot lidera con 8,328 eventos cross-wiki (toca 6 wikis distintas, comportamiento típico de bots de mantenimiento globales). **El humano más activo es PantheraLeo1359531** con 7,826 eventos en una sola wiki — un editor casi a la par de los bots prolíficos, vale la pena revisar si es legítimo. `6D` y `Goutam1962` son otros humanos en el top-10.

![](charts_etapa5/q4_top_users.png)

---

## Patrones y anomalías

### 11. Heatmap wiki × tipo de cambio

**Qué pregunta:** ¿Qué patrones de actividad tiene cada wiki por tipo de cambio?

Matriz de las wikis más activas:

| Wiki | categorize | edit | log | new |
|---|---|---|---|---|
| commonswiki | 1,145 | 1,446 | 92 | 20 |
| wikidatawiki | 0 | 2,399 | 86 | 97 |
| enwiki | 338 | 574 | 69 | 16 |
| zhwiktionary | 369 | 0 | 0 | 59 |
| enwiktionary | 140 | 35 | 35 | 5 |
| frwiki | 101 | 94 | 10 | 4 |
| dewiki | 27 | 80 | 13 | 1 |

**Lectura:** cada wiki tiene su "huella". `wikidatawiki` es casi puro `edit` (2,399 vs ~190 en los otros tipos juntos), porque la edición de items de datos es su core. `zhwiktionary` es solo `categorize` y `new`. `commonswiki` mezcla `categorize` y `edit` con balance.

![](../spark/output/charts/04_heatmap.png)

### 12. Diversidad por entropía (Shannon)

**Qué pregunta:** ¿Qué wikis tienen actividad más diversa entre tipos de cambio vs concentrada en un solo tipo?

Calculamos la entropía de Shannon sobre la distribución de tipos de cambio en cada wiki, normalizada al máximo posible. Cerca de 1 = actividad muy repartida; cerca de 0 = un solo tipo domina.

Top wikis por entropía:

| Wiki | Total eventos | Entropía normalizada | Tipos distintos | Tipo dominante |
|---|---|---|---|---|
| frwiktionary | 12 | 1.00 | 2 | categorize (50%) |
| kawiki | 13 | 0.996 | 2 | edit (54%) |
| idwiki | 24 | 0.97 | 4 | edit (38%) |
| simplewiki | 11 | 0.95 | 2 | edit (64%) |
| cswiki | 31 | 0.94 | 4 | edit (32%) |
| rowiki | 21 | 0.93 | 3 | categorize (52%) |
| euwiki | 18 | 0.92 | 2 | categorize (67%) |

**Lectura:** las wikis con entropía cerca de 1 son las que tienen su actividad bien repartida entre todos los tipos. Las wikis grandes (commonswiki, enwiki) tienen entropía menor porque están dominadas por uno o dos tipos. Una entropía alta en una wiki pequeña sugiere que su comunidad realiza variedad de actividades (no solo editar).

![](../spark/output/charts/06_change_type_entropy.png)

### 13. Picos anómalos por hora (z-score)

**Qué pregunta:** ¿En qué horas tuvo cada wiki una actividad inusualmente alta?

Esta consulta saca el z-score de cada hora respecto al promedio de su wiki. Un z-score alto significa que esa hora fue significativamente más activa que el promedio.

> **Nota:** en la corrida actual la mayoría de wikis tienen eventos en una sola hora del día (porque corremos el productor en sesiones puntuales), entonces los z-scores quedan en 0. El script lo detecta automáticamente y muestra el top por volumen como respaldo. Para detectar picos reales, conviene dejar el productor corriendo varias horas seguidas.

**Lectura:** con más historia, esta consulta detectaría por ejemplo picos de edición por eventos noticiosos o ráfagas inusuales de bots que podrían indicar abuso.

![](../spark/output/charts/07_activity_anomalies.png)

### 14. Señales de reversión y vandalismo

**Qué pregunta:** ¿En qué wikis hay más comentarios que sugieren rollbacks, deshacer cambios o vandalismo?

Esta consulta usa regex sobre el campo `comment` de cada evento buscando palabras como `revert`, `rollback`, `undo`, `vandal`, `spam` y sus equivalentes en español.

**Lectura:** las wikis con tasas altas de reversión suelen ser las que más sufren de ediciones de baja calidad o vandalismo, y son candidatas naturales para enfocar la moderación.

![](../spark/output/charts/09_revert_vandalism_signals.png)

---

## Meta

### 15. Cobertura del enriquecimiento estático

**Qué pregunta:** ¿Qué porcentaje del stream está mapeado en nuestro catálogo estático de wikis?

| Coverage | Eventos | Wikis distintas | % del total |
|---|---|---|---|
| `enriched` | 97,419 | 39 | **84.1%** |
| `unmapped` | 18,462 | 205 | **15.9%** |

**Lectura:** el catálogo cubre la cabeza del stream con holgura. El 16% no mapeado son 205 wikis pequeñas que individualmente aportan muy poco. La cobertura mejoró respecto a corridas anteriores porque al acumular más datos las wikis catalogadas dominan más.

![](charts_etapa5/q6_coverage.png)

---

## Trazabilidad del dato

Cada una de estas 15 consultas se alimenta de datos que pasaron por las 4 capas del pipeline: Wikimedia → Kafka → Cassandra → Spark. Si quieres ver el recorrido completo de un evento concreto, consulta [docs/etapa5_lifecycle.md](etapa5_lifecycle.md).
