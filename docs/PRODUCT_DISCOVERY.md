# Product Discovery — Fase 0

Fecha de inicio formal: 2026-07-11

## Alcance

Este documento registra el descubrimiento inicial de producto para CarCulture.site. No define arquitectura, stack definitivo, backend, frontend ni infraestructura.

Objetivo de Fase 0: entender los canales de Car Culture Colombia, la audiencia probable, el valor diferencial del sitio y un MVP pequeño antes de construir.

## Fuentes inspeccionadas

- `AGENTS.md`
- `README.md`
- `docs/PROJECT_CONTEXT.md`
- `docs/PROJECT_STATUS.md`
- `docs/BACKLOG.md`
- `docs/ROADMAP.md`
- https://www.youtube.com/@CarCultureColombia
- https://www.youtube.com/@CarCultureColombiaTV
- Feeds RSS públicos de YouTube asociados a los canales observados.

## Limitaciones de la investigación

- La extracción Markdown de YouTube devolvió contenido muy limitado: principalmente título de página, footer y enlaces generales.
- El HTML de YouTube sí expuso metadatos y fragmentos, pero puede mezclar canales relacionados, por lo que los conteos de suscriptores o videos se tratan con cautela.
- Los feeds RSS permitieron observar títulos, fechas, descripciones, enlaces, miniaturas y algunas estadísticas visibles, pero no sustituyen una investigación completa de audiencia, comentarios, retención o analítica interna.
- No se usó información privada ni analítica interna de los canales.

## Hechos observados

### Car Culture Colombia

- Canal: `Car Culture Colombia`.
- URL pública: https://www.youtube.com/@CarCultureColombia
- ID observado vía RSS/HTML: `UCVLpHLKCuKBJXaz_1LlEUDA`.
- Fecha de publicación del canal observada en RSS: `2012-06-05T16:15:41+00:00`.
- Descripción observada en metadatos: “¡El canal de la cultura automovilística Colombiana! De las calles a YouTube...”
- Títulos recientes observados incluyen:
  - “ASI ES UNA CARRERA CALLEJERA DE 50 KM | ABORDO BMW M235 Y M3 E46 VUELTA A ORIENTE”
  - “ES MEJOR RENAULT QUE AUDI? CALIFICANDO CARROS DE SEGUIDORES PARTE 2”
  - “BMW 135i DE 650HP VS BMW M240i DE 450HP”
  - “BMW M3 V8 VS PORSCHE CAYMAN GTS | RODANDO DE MEDELLIN A MARINILLA CON EL CLUB BMW”
  - “VIMOS MAS DE 100 DEPORTIVOS EN EL MEJOR RALLY DE COLOMBIA | FERRARI - LAMBORGHINI - MCLAREN”

### Car Culture TV

- Canal: `Car Culture TV`.
- URL pública: https://www.youtube.com/@CarCultureColombiaTV
- ID observado vía RSS/HTML: `UCmKkEXrKvpm3UqlH_cLKmBg`.
- Fecha de publicación del canal observada en RSS: `2025-11-04T17:45:17+00:00`.
- Descripción observada en metadatos: “Canal secundario de Car Culture Colombia, resúmenes de streams clips, todo el contenido es sacado de los Streams en KICK: CarCultureColombia”.
- Títulos recientes observados incluyen:
  - “Le puse llantas NUEVAS al BMW M235i… pero ahora quiero cambiar los rines”
  - “HONDA CIVIC TURBO! UN PROYECTAZO...”
  - “Nos Prestaron una Mercedes-AMG GLE 63… y No Queríamos Devolverla”
  - “Entramos a una Mancave que No Parece Colombia”
  - “LAS CARRERAS ILEGALES DE LAS PALMAS...”
- Varios enlaces recientes del RSS apuntan a `/shorts/`, lo que evidencia uso de formato corto.

## Función probable de cada canal

### Hechos

- `Car Culture Colombia` se presenta como canal de cultura automovilística colombiana.
- `Car Culture TV` se presenta explícitamente como canal secundario con clips, resúmenes y contenido tomado de streams en Kick.

### Inferencias

- El canal principal cumple la función de pieza editorial central: videos más producidos, experiencias, rodadas, carreras, comparaciones y comunidad automotriz.
- El canal secundario funciona como capa de distribución rápida: clips, highlights, Shorts, fragmentos de stream y contenido más frecuente o experimental.
- Ambos canales se refuerzan: el principal construye marca y narrativa; el secundario mantiene frecuencia, descubrimiento y continuidad entre streams, Shorts y comunidad.

### Hipótesis pendientes

- La audiencia puede percibir el canal secundario como complemento, no como contenido de igual jerarquía editorial.
- Los clips pueden servir como puerta de entrada para nuevos visitantes hacia videos principales, streams o series.
- Los usuarios podrían necesitar una forma más clara de entender qué ver primero dentro del universo Car Culture.

## Tipos principales de contenido

### Observados

- Carreras, rodadas y rutas.
- Comparaciones entre carros.
- Videos con clubes, seguidores y comunidad.
- Reviews o mini reviews de vehículos.
- Contenido de deportivos, supercars y carros modificados.
- Clips y highlights derivados de streams.
- Shorts con momentos específicos, humor, sonido, spotting o reacciones.
- Proyectos/modificaciones de vehículos, por ejemplo BMW M235i.
- Experiencias premium o espacios automotrices, por ejemplo mancaves o rallies.

### Inferidos

- La narrativa combina cultura automotriz local, entretenimiento, aspiración, comunidad y performance.
- Medellín y Colombia aparecen como contexto importante del contenido.
- El contenido parece depender tanto de vehículos destacados como del “parche” o comunidad alrededor de ellos.

## Audiencia probable

### Inferencias

- Seguidores actuales de Car Culture Colombia que quieren encontrar contenido relevante sin depender solo del orden cronológico de YouTube.
- Entusiastas de carros en Colombia interesados en deportivos, modificaciones, rodadas, carreras, eventos y cultura local.
- Nuevos visitantes que llegan por Shorts, búsquedas de modelos específicos o contenido de Medellín/Colombia.
- Audiencia joven o digital que consume YouTube, Shorts, Kick e Instagram.

### Hipótesis pendientes

- Los seguidores valoran más una curaduría por temas que un archivo completo cronológico.
- Hay interés en descubrir series, proyectos y vehículos recurrentes.
- Una parte de la audiencia podría buscar información práctica: qué carro apareció, specs, ruta, evento, taller o episodio relacionado.

## Diferencias y relación entre canales

| Aspecto | Car Culture Colombia | Car Culture TV |
| --- | --- | --- |
| Rol observado | Canal principal | Canal secundario |
| Antigüedad observada | 2012 | 2025 |
| Formato dominante inferido | Videos principales y narrativos | Clips, Shorts, highlights y stream-derived content |
| Función de producto | Construir archivo editorial principal | Mantener frecuencia y descubrimiento rápido |
| Relación | Fuente central de marca | Complemento y amplificador |

## Valor potencial de CarCulture.site más allá de incrustar videos

CarCulture.site debería aportar estructura editorial y descubrimiento. Valor propuesto inicial:

> Organizar el universo de Car Culture Colombia para que seguidores actuales y nuevos visitantes encuentren rápido los mejores videos, proyectos, clips y temas sin depender del orden cronológico de YouTube.

Valor adicional posible:

- Curaduría por categorías: carreras, rodadas, reviews, proyectos, comunidad, clips.
- Rutas de descubrimiento: “empieza aquí”, “mejores videos”, “proyectos activos”, “clips destacados”.
- Contexto propio alrededor de cada video: vehículo, ubicación, tipo de contenido, canal origen, serie relacionada y enlaces relevantes.
- Jerarquía entre contenido principal y clips, evitando mezclar todo al mismo nivel.
- SEO con páginas indexables por tema, vehículo, serie o experiencia, siempre agregando estructura propia y no copiando contenido indiscriminadamente.

## MVP pequeño, útil y verificable

### Objetivo principal del MVP

Validar si una curaduría organizada por temas aporta más valor que navegar los canales únicamente en orden cronológico.

### Audiencia inicial

- Primaria: seguidores actuales que quieren reencontrar o descubrir contenido relevante.
- Secundaria: nuevos visitantes interesados en cultura automotriz colombiana.

### Alcance del MVP

- Una experiencia editorial mínima con contenido seleccionado, no un catálogo completo.
- Máximo tres tipos de contenido iniciales:
  1. Videos principales seleccionados.
  2. Clips/highlights seleccionados del canal secundario.
  3. Proyectos o series recurrentes cuando puedan identificarse con evidencia suficiente.
- Categorías iniciales sugeridas:
  - Carreras/rodadas.
  - Reviews/comparaciones.
  - Comunidad/proyectos.

### Fuera de alcance del MVP

- Login, perfiles o comunidad propia.
- Comentarios propios.
- CMS avanzado.
- Marketplace.
- Integración automática obligatoria con YouTube/Kick.
- Backend, frontend o infraestructura durante Fase 0.

## Riesgos reales del producto

| Riesgo | Impacto | Probabilidad | Mitigación inicial |
| --- | --- | --- | --- |
| El sitio no aporta valor más allá de YouTube. | Alto | Media | Definir curaduría, contexto y navegación editorial antes de construir. |
| Audiencia demasiado amplia o poco accionable. | Alto | Media | Limitar MVP a seguidores actuales y nuevos visitantes interesados en contenido organizado. |
| Confusión entre canal principal y secundario. | Medio | Alta | Establecer jerarquía editorial: principal como contenido central, TV como clips/highlights. |
| Evidencia incompleta por limitaciones de YouTube. | Medio | Alta | Registrar fuentes, evitar afirmar datos no verificados y validar con revisión manual/analítica si está disponible. |
| MVP demasiado grande. | Alto | Media | Máximo tres tipos de contenido, sin features comunitarias ni integraciones complejas. |
| Dependencia de plataformas externas. | Medio | Media | No basar el valor únicamente en embeds o scraping; priorizar metadata curada y contenido propio estructurado. |
| Riesgo reputacional por contenido asociado a conducción riesgosa. | Alto | Media | Enmarcar el producto como cultura automotriz responsable y evitar promover conductas peligrosas. |

## Supuestos e hipótesis a validar

- La curaduría temática mejora el descubrimiento frente al feed cronológico de YouTube.
- Los clips del canal secundario funcionan mejor como apoyo o entrada, no como contenido principal.
- Los visitantes valoran páginas por vehículo, proyecto o serie.
- El contenido local colombiano es un diferenciador suficiente para SEO y comunidad.
- El sitio puede complementar YouTube/Kick sin competir directamente con ellos.
- El público entiende y valora una separación entre videos principales, clips y proyectos.

## Criterios medibles para cerrar Fase 0

Fase 0 podrá cerrarse cuando se cumpla todo lo siguiente:

1. Audiencia primaria documentada y máximo dos audiencias secundarias definidas.
2. Propuesta de valor del sitio expresada en una frase clara y validable.
3. Mapa inicial con al menos tres categorías de contenido, cada una marcada como hecho, inferencia o hipótesis.
4. MVP definido con máximo tres tipos de contenido y un objetivo principal de usuario.
5. Al menos tres riesgos documentados con impacto, probabilidad y mitigación inicial.
6. Al menos cinco supuestos explícitos con método de validación pendiente.
7. Criterio de no construcción documentado: si no se encuentra valor diferencial frente a YouTube/Kick, no se debe avanzar a implementación completa.
8. Backlog de Fase 0 priorizado con tareas de validación de producto.
9. Aprobación humana explícita para pasar a Fase 1 — Definición técnica.

## Recomendación de siguiente paso

Validar manualmente una muestra pequeña de contenido destacado de ambos canales y convertirla en un mapa editorial inicial: categorías, series/proyectos, canal origen, razón para destacar y evidencia.
