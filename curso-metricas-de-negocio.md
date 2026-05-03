# Curso: De Cero a Experto en Métricas de Negocio para Ingenieros de Software

> *"Si no podés medirlo, no podés mejorarlo. Y si lo que medís no se traduce en plata, probablemente no le importa a nadie."*

Este curso está diseñado para transformar a un desarrollador que solo piensa en latencia y código, en un ingeniero con mentalidad de producto (**Product Engineer**). Usamos el ecosistema de **Mercado Libre (MELI)** como hilo conductor porque condensa todos los problemas interesantes: catálogo masivo, búsqueda, recomendaciones, checkout, logística, fraude y experimentación a escala.

---

## Tabla de Contenidos

- [Módulo 0: Cómo usar este curso](#módulo-0-cómo-usar-este-curso)
- [Módulo 1: El Cambio de Paradigma (De Código a Valor)](#módulo-1-el-cambio-de-paradigma-de-código-a-valor)
- [Módulo 2: Monitoreo en Producción (Salud del Sistema)](#módulo-2-monitoreo-en-producción-salud-del-sistema)
- [Módulo 3: Evaluación de Motores de Recomendación (El núcleo matemático)](#módulo-3-evaluación-de-motores-de-recomendación-el-núcleo-matemático)
- [Módulo 4: Dinámicas de Interfaz y Comportamiento del Usuario](#módulo-4-dinámicas-de-interfaz-y-comportamiento-del-usuario)
- [Módulo 5: Experimentación Continua y A/B Testing](#módulo-5-experimentación-continua-y-ab-testing)
- [Módulo 6: Proyecto Final Integrador](#módulo-6-proyecto-final-integrador)
- [Glosario rápido](#glosario-rápido)

---

## Módulo 0: Cómo usar este curso

**Audiencia.** Ingeniería de software con foco en backend que ya domina HTTP, bases de datos y arquitectura de microservicios, pero que rara vez tuvo que defender un cambio frente a un dashboard de negocio.

**Forma de estudio recomendada.**

1. Leer el módulo en orden — los conceptos se apilan.
2. Hacer los ejercicios al final de cada sección. La intuición se construye calculando, no leyendo.
3. Después de cada módulo, abrir un dashboard real (de tu empresa o público) y reidentificar los conceptos vistos.
4. El Módulo 6 es el examen: si lo podés resolver sin volver atrás, terminaste el curso.

**Convención de notación.** Usamos texto plano para fórmulas largas, y donde la matemática lo amerita, una representación compacta. No hace falta saber cálculo; sí hace falta entender promedios, proporciones y distribuciones.

---

## Módulo 1: El Cambio de Paradigma (De Código a Valor)

### 1.1 De feature factory a product engineering

La mayoría de las organizaciones de software operan como **feature factories**: el éxito se mide por *features entregadas* (PRs mergeados, sprints cerrados, tickets resueltos). El problema es que entregar una feature no garantiza haber producido valor. Una feature puede:

- No ser usada (problema de descubribilidad).
- Ser usada y no mover ninguna métrica (problema de impacto).
- Ser usada y empeorar otras métricas (problema de canibalización o regresión).

El **product engineer** opera con una mentalidad distinta: cada cambio se traduce, antes de codearse, en una **hipótesis cuantificable**. La pregunta deja de ser *"¿está terminado?"* y pasa a ser *"¿movió la aguja?"*. Esto cambia tres cosas:

| Aspecto                   | Feature factory         | Product engineering                     |
| ------------------------- | ----------------------- | --------------------------------------- |
| Definición de "done"      | Mergeado y deployado    | Validado por métricas en producción     |
| Ciclo de feedback         | PR review               | A/B test + observación de KPIs          |
| Métrica de éxito personal | Velocity / story points | Impacto agregado en métricas de negocio |
| Postmortems               | Solo en outages         | También en experimentos fallidos        |

### 1.2 El embudo de conversión: anatomía de una compra en MELI

El embudo (*funnel*) es la abstracción central del e-commerce. Modela el camino desde que el usuario llega al sitio hasta que paga. En MELI, una versión simplificada se ve así:

```
[Home / Búsqueda / Deep link]
            │
            ▼
   [Search Results Page (SRP)]
            │  CTR_search
            ▼
[Product Detail Page (PDP / VIP)]
            │  Add-to-cart rate
            ▼
       [Carrito]
            │  Checkout start rate
            ▼
       [Checkout]
            │  Payment success rate
            ▼
   [Compra confirmada (GMV)]
            │
            ▼
   [Post-venta: envío, review, recompra]
```

Cada flecha es una **tasa de conversión parcial**. La conversión global del sitio es el producto de todas:

```
CVR_global = CTR_search × ATC_rate × Checkout_start × Payment_success
```

Si cada paso tiene 50% de conversión, la conversión global es 0.5⁴ = **6.25%**. Esto explica por qué optimizaciones que parecen pequeñas (subir un paso del 50% al 55%) tienen efecto multiplicativo: mover un solo paso 5 puntos puede subir la conversión global ~10%.

**Implicancia ingenieril.** Toda mejora técnica debe localizarse en un paso del embudo. *"Mejoré la latencia del search"* es vago; *"reduje p95 de SRP de 800ms a 450ms y subí CTR_search del 22% al 24%"* es accionable.

### 1.3 Métricas core de negocio

Estas son las métricas que aparecen en cualquier review ejecutivo de e-commerce. Hay que conocerlas con definición exacta porque las ambigüedades cuestan caro en discusiones.

#### CTR — Click-Through Rate

```
CTR = clicks / impresiones
```

Mide cuántas de las cosas mostradas fueron tocadas. Es la métrica más temprana del embudo.

**Sutilezas:**
- ¿Qué cuenta como impresión? ¿Renderizado en el DOM o visto en viewport? (Lo desarrollamos en el Módulo 4.)
- ¿Qué cuenta como click? ¿Tap en la card o en el botón "comprar"?
- CTR sin contexto es engañoso: un CTR del 80% en un carrusel de 3 ítems no es comparable con 5% en un grid de 60 resultados.

#### CVR — Conversion Rate

```
CVR = compras / sesiones (o visitas, o usuarios únicos)
```

El denominador define la métrica. Por eso conviven varias variantes:

- **Session CVR:** compras / sesiones. Refleja eficiencia de la sesión.
- **User CVR:** compradores únicos / visitantes únicos. Refleja eficiencia del usuario.
- **Item CVR (PDP CVR):** compras de un ítem / visitas a su PDP. Métrica de calidad del listing.

#### AOV — Average Order Value

```
AOV = GMV / cantidad de órdenes
```

Si el AOV sube, cada compra "rinde" más. Una recomendación de cross-sell exitosa sube AOV. Importante: el AOV puede subir simplemente porque cayeron las compras de bajo ticket, no porque la gente esté comprando más. Por eso siempre se mira junto a la **cantidad de órdenes**.

#### GMV — Gross Merchandise Volume

```
GMV = Σ (precio × cantidad) de todas las compras confirmadas
```

Es el "ingreso bruto" del marketplace, antes de descontar comisiones, fees, devoluciones y fraude. Es la métrica que más mira el negocio porque resume volumen × ticket promedio.

**Identidad fundamental:**

```
GMV = Visitantes × CVR × AOV
```

Esta fórmula es la **brújula del product engineer**. Cualquier proyecto, en última instancia, ataca uno de los tres factores:

- **Marketing / SEO / app push:** sube *Visitantes*.
- **Ranking, recos, UX, performance:** sube *CVR*.
- **Cross-sell, bundles, upsell, financiación:** sube *AOV*.

### 1.4 Métricas operativas básicas: la infraestructura es un input del negocio

Acá es donde el ingeniero de backend reconcilia su mundo (latencia, throughput, errores) con el mundo del negocio (CVR, GMV).

#### Latencia: por qué p50 miente y p99 importa

La latencia se reporta en **percentiles**, no en promedios. El promedio es vulnerable a outliers y a distribuciones de cola larga, que son la regla en sistemas distribuidos.

- **p50 (mediana):** el 50% de las requests fueron más rápidas que este valor.
- **p95:** el 95% fueron más rápidas. Captura usuarios "lentos pero comunes".
- **p99:** el 1% peor. Captura el comportamiento bajo presión, contención, GC pauses, redes degradadas.
- **p99.9:** captura outliers reales. En sistemas con millones de requests/día, ese 0.1% son miles de usuarios.

**Regla de oro de Amazon (replicable en MELI):** cada 100ms adicionales de latencia en el path crítico de checkout cuesta ~1% de conversión. La cifra exacta varía, pero el orden de magnitud se sostiene en estudio tras estudio.

#### Throughput

```
Throughput = requests procesadas / unidad de tiempo (RPS, QPS)
```

Importa porque define el techo de visitantes que el sistema soporta. En eventos como **Cyber Monday** o **Hot Sale**, el sistema se enfrenta a picos de 5×–20× el tráfico normal. Si el sistema no escala, no es un problema técnico: es un problema de GMV perdido. Cada minuto caído en pico equivale a cientos de miles a millones de dólares.

#### La curva latencia × conversión

La relación no es lineal: tiene un **codo**. Hasta ~200ms el usuario no nota. De 200ms a ~1s la conversión cae suavemente. Pasados 3s la caída se acelera y empiezan los abandonos masivos. El gráfico mental:

```
CVR
 │ ─────────╮
 │          ╲
 │           ╲
 │            ╲___
 │                ╲___
 └──────────────────────── latencia
   200ms   1s   3s    10s
```

#### Tasa de error y su efecto en negocio

Un 500 o un timeout en la SRP no solo es un fallo técnico: es un usuario que probablemente no vuelve a intentar. La regla práctica es que **errores en el path de compra cuestan ~10× más en CVR que en sesiones de browsing**, porque la intención de compra es perecedera.

### 1.5 Ejercicios del Módulo 1

1. **Cálculo de embudo.** Un sitio tiene 10M de visitas/mes, CTR_search 25%, ATC 30%, checkout-start 60%, payment-success 80%. ¿Cuál es el CVR global? Si subo payment-success al 85%, ¿cuántas compras adicionales mensuales gano?
2. **Trade-off latencia/CVR.** Mi equipo propone una nueva ronda de ranking con un modelo más pesado: sube hipotéticamente CVR 1.5% pero agrega 250ms a p95 de la SRP. Asumiendo la regla de "100ms = 1% de CVR", ¿es buen negocio?
3. **AOV engañoso.** El AOV de mi marketplace subió 8% mes a mes. El equipo de finanzas está feliz. ¿Qué dos métricas adicionales pedís antes de celebrar?

---

## Módulo 2: Monitoreo en Producción (Salud del Sistema)

> Antes de medir si el algoritmo es inteligente, hay que medir si el sistema está vivo y responde como debe.

### 2.1 Instrumentación y telemetría

**Telemetría** es la práctica de emitir señales desde el sistema para que sean observadas, agregadas y analizadas externamente. Las tres familias clásicas (los "tres pilares") son:

| Pilar | Qué es | Ejemplo en MELI | Herramientas típicas |
|---|---|---|---|
| **Métricas** | Series temporales numéricas agregadas | "RPS del search service por host" | Datadog, Prometheus, New Relic |
| **Logs** | Eventos discretos textuales/estructurados | "User X clickeó item Y a las T" | Kibana / ELK, Splunk, Loki |
| **Trazas** | Grafo de spans que sigue una request | "GET /search → 4 RPCs → DB" | Jaeger, Datadog APM, Zipkin |

A esto se suma una cuarta capa cada vez más relevante: los **eventos de producto** (también llamados *clickstream* o *behavioral events*), que viven entre logs y métricas. Son el insumo de los dashboards de negocio.

#### Eventos de producto: el contrato

Un evento de producto típico tiene esta forma:

```json
{
  "event_name": "search_results_viewed",
  "event_id": "uuid-...",
  "ts": "2026-05-03T14:22:33.123Z",
  "user_id": "u-123",
  "session_id": "s-abc",
  "device": "android",
  "app_version": "12.4.0",
  "context": {
    "query": "auriculares bluetooth",
    "category": "MLA1051",
    "page": 1,
    "items_count": 50
  },
  "experiment_buckets": {
    "exp_ranker_v3": "treatment_b",
    "exp_pdp_redesign": "control"
  }
}
```

Las cosas no negociables:

1. **Identidad estable** (`user_id` o `anonymous_id`): sin esto no podés calcular CVR por usuario ni hacer A/B testing.
2. **`session_id`:** te permite reconstruir el viaje.
3. **Timestamp con timezone:** sin esto cualquier análisis temporal es un caos.
4. **`experiment_buckets`:** todo evento debe llevar el contexto de qué experimentos vio el usuario en ese momento. Es la única forma de atribuir efectos.
5. **Versión del esquema:** cuando cambies el evento (y vas a cambiarlo), necesitás migrar análisis viejos.

#### El patrón backend → bus → warehouse

El flujo estándar:

```
[App / Web]  →  [Backend]  →  [Bus de eventos]  →  [Warehouse / Lake]
                                  (Kafka)          (BigQuery, Snowflake)
                                                          │
                                                          ▼
                                               [Dashboards / Modelos]
```

**Decisión clave: ¿quién emite el evento?** Hay tres escuelas:

- **Cliente (app/web):** captura todo lo que pasa en UI (impresiones, scrolls). Riesgo: ad blockers, pérdida de eventos en redes pobres, manipulación.
- **Backend:** captura lo que el server sabe con certeza (compras, login, requests). Es la **fuente de verdad** para métricas financieras.
- **Híbrido:** lo más común. UI captura interacción visual, backend confirma transacciones. Las métricas críticas se reconcilian server-side.

### 2.2 Métricas guardarraíl (Guardrail Metrics)

Una **guardrail metric** es una métrica que **no querés que empeore**, aunque tu cambio busque mejorar otra cosa. Son la red de seguridad de la experimentación.

#### Por qué existen

Imaginá que probás un nuevo modelo de ranking que sube CTR 3%. Excelente. Pero al mismo tiempo:

- Triplicó el consumo de CPU.
- Subió p99 de la SRP en 400ms.
- Aumentó la tasa de errores 5xx en 0.5pp.
- Cayó el CVR final 0.8% (porque el usuario clickea más pero compra peor).

Sin guardrails, el dashboard te dice "subió CTR" y deployás. Con guardrails, **el experimento se rechaza** aunque la métrica primaria haya subido.

#### Familia típica de guardrails

| Categoría | Ejemplos |
|---|---|
| **Performance** | p95/p99 de latencia, tiempos de render, TTI (time to interactive) |
| **Confiabilidad** | Tasa de 5xx, tasa de timeouts, tasa de fallback |
| **Recursos** | CPU%, memoria, costo de infra ($/request) |
| **Negocio downstream** | CVR final, GMV, AOV, tasa de devolución |
| **Calidad de catálogo** | Diversidad, cobertura, % de productos repetidos |
| **Riesgo** | Tasa de fraude, tasa de chargebacks, % de reclamos |
| **Experiencia** | Bounce rate, sesiones cortas (<5s), tasa de NPS detractor |

#### Cómo se usan en práctica

En un experimento, los guardrails se configuran con **umbrales** y **tests estadísticos** propios. La regla típica:

> *"Si el guardrail empeora con significancia estadística más allá del umbral predefinido, el experimento se aborta o se revisa, sin importar el resultado de la métrica primaria."*

Por ejemplo: "p99 de SRP no puede subir más de 5% con p < 0.01 sostenido por 24h".

### 2.3 Tasas de degradación y fallback

Los sistemas distribuidos fallan. La pregunta no es *si* fallan sino *cómo* degradan.

#### Patrones de degradación

- **Cache fallback:** si el servicio principal no responde, devolver una respuesta cacheada (potencialmente stale).
- **Default ranking:** si el ranker personalizado falla, devolver el ranking más popular.
- **Empty state controlado:** si nada funciona, devolver una respuesta vacía pero válida en lugar de un 5xx.
- **Circuit breaker:** después de N fallos, dejar de llamar al servicio caído por un tiempo.

#### Cómo se mide

```
fallback_rate = requests_servidas_por_fallback / requests_totales
```

Esta métrica tiene que estar en el dashboard junto al CVR. Un experimento que sube CVR 2% pero dispara fallback_rate del 1% al 12% no está mejorando: está sirviendo respuestas degradadas que parecen mejor por sesgo de selección (los usuarios con red mala ven menos productos y compran lo de siempre).

**Regla pragmática:** todo fallback debe ser **observable como tal**. Etiquetá la respuesta (`X-Source: cache-fallback`) y emití un evento. Si no podés distinguir una respuesta sana de una degradada, no podés interpretar tus métricas.

### 2.4 Trazabilidad (Distributed Tracing)

Una request a `/search` en MELI puede tocar 20+ servicios: auth, feature flags, query understanding, retrieval, ranker, decoración con stock/precio, fraud signals, ads, etc. Cuando algo va mal —o lento— necesitás saber **dónde**.

#### Anatomía de una traza

```
Trace (trace_id = T1)
└── Span: GET /search (200ms)
    ├── Span: query_understanding (15ms)
    ├── Span: retrieval (60ms)
    │   ├── Span: ES_query (45ms)
    │   └── Span: vector_search (40ms)
    ├── Span: ranker_v3 (70ms)
    │   └── Span: model_inference (55ms)
    └── Span: decoration (45ms)
        ├── Span: prices_service (12ms)
        ├── Span: stock_service (18ms)
        └── Span: ads_injection (30ms)
```

Cada span tiene `trace_id`, `parent_span_id`, `start`, `duration`, atributos. La propagación se hace con headers (`traceparent`, `tracestate` — estándar W3C).

#### Cómo conecta con negocio

Las trazas no son solo para debugging. Permiten responder preguntas como:

- *"¿En qué paso del search se gasta el p99?"* → te dice dónde optimizar para mover CVR.
- *"¿Los usuarios con experimento X tienen latencia distinta a los de control?"* → detecta sesgos de performance que invalidan A/B tests.
- *"¿Las requests que terminan en compra tienen perfil distinto a las que abandonan?"* → identifica patrones de degradación silenciosa.

### 2.5 Ejercicios del Módulo 2

1. **Diseño de evento.** Diseñá el esquema de evento `add_to_cart` para MELI. Listá los 8–10 campos imprescindibles y justificá cada uno. ¿Cuál sería emitido por el cliente y cuál por el backend?
2. **Guardrails para ranker.** Tu equipo va a A/B testear un nuevo modelo de ranking en SRP. Definí 5 guardrails: 1 de performance, 1 de confiabilidad, 1 de recursos, 1 de negocio downstream, 1 de calidad de catálogo. Para cada uno, especificá métrica, umbral y nivel de significancia.
3. **Lectura de fallback.** Un dashboard muestra: CVR +3%, fallback_rate +5pp, p99 estable. ¿Qué hipótesis podés formar? ¿Qué pedirías ver antes de aprobar el deploy?

---

## Módulo 3: Evaluación de Motores de Recomendación (El núcleo matemático)

Acá el ingeniero de backend aprende a evaluar la **calidad** de sus propios cálculos de manera empírica, no estética. *"El ranking se ve mejor"* no es una métrica. Estas son.

### 3.1 La distinción fundamental: offline vs online

- **Métricas offline:** se calculan sobre datasets históricos (logs, datasets etiquetados, judgments humanos). No requieren tráfico real. Sirven para iterar rápido.
- **Métricas online:** se calculan en producción, sobre el comportamiento real de usuarios. Son la verdad última, pero costosas y lentas.

La buena praxis es: **iterar offline, validar online**. Un modelo que mejora ofline pero no online tiene un problema de proxy (la métrica offline no está midiendo lo que importa) o de **distribution shift** (el dataset histórico no representa al tráfico actual).

### 3.2 Precision y Recall

Vienen de Information Retrieval clásico. Casi todo lo demás se construye encima.

Dado un conjunto de **resultados relevantes** (los productos que el usuario realmente quería) y un conjunto de **resultados retornados** por tu sistema:

```
Precision = |relevantes ∩ retornados| / |retornados|
Recall    = |relevantes ∩ retornados| / |relevantes|
```

- **Precision:** de los que mostré, ¿cuántos son buenos? *"Cuán limpio es lo que muestro."*
- **Recall:** de los buenos que existen, ¿cuántos mostré? *"Cuán exhaustivo soy."*

#### El trade-off

Subir uno tiende a bajar el otro. Mostrar pocos resultados muy seguros → precision alta, recall bajo. Mostrar todo el catálogo → recall 100%, precision misérrima.

#### Precision@k y Recall@k

En sistemas reales no mostrás *todo*: mostrás un top-K (k=10, k=20…). Las versiones útiles son:

```
Precision@k = |relevantes en top-k| / k
Recall@k    = |relevantes en top-k| / |relevantes totales|
```

Para un ranker de SRP con K=20, Precision@20 te dice cuántos de los 20 primeros eran buenos resultados.

#### F1: el promedio armónico

```
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

Penaliza más los desbalances que un promedio aritmético. Útil cuando querés un único número, pero perdés interpretabilidad.

#### El problema del "ground truth"

¿Cómo sabés qué es relevante? Hay tres escuelas:

1. **Etiquetado humano:** caro, lento, gold standard.
2. **Comportamiento implícito:** click → relevante, compra → muy relevante. Más barato, pero sesgado por position bias (Módulo 4).
3. **Híbrido:** judgments humanos para queries críticas, implícito para el resto.

### 3.3 Calidad del ranking: NDCG

Precision@k trata todos los slots por igual. Pero en una SRP, **el orden importa**: un buen producto en posición 1 vale más que el mismo en posición 20.

#### DCG — Discounted Cumulative Gain

```
DCG@k = Σ (rel_i / log2(i + 1))   para i = 1..k
```

donde `rel_i` es la relevancia del ítem en la posición `i` (puede ser binaria 0/1 o graduada 0–4: irrelevante, marginal, relevante, muy relevante, perfecto).

El término `log2(i+1)` es el **descuento por posición**: el ítem 1 cuenta 1×, el ítem 2 cuenta 1/log2(3) ≈ 0.63×, el ítem 10 cuenta 1/log2(11) ≈ 0.29×. Posiciones más bajas valen menos.

#### NDCG — Normalized DCG

DCG no es comparable entre queries (queries con muchos relevantes tienen DCG mayor). Se normaliza dividiendo por el **DCG ideal** (el que conseguirías ordenando perfectamente):

```
NDCG@k = DCG@k / IDCG@k
```

Resultado: un valor entre 0 y 1, comparable entre queries.

#### Ejemplo concreto

Top-5 retornado, con relevancias graduadas (0–3):

| Posición | Ítem | Relevancia |
|---|---|---|
| 1 | A | 3 |
| 2 | B | 2 |
| 3 | C | 0 |
| 4 | D | 1 |
| 5 | E | 0 |

```
DCG@5 = 3/log2(2) + 2/log2(3) + 0/log2(4) + 1/log2(5) + 0/log2(6)
      = 3/1.000 + 2/1.585 + 0 + 1/2.322 + 0
      ≈ 3.000 + 1.262 + 0 + 0.431 + 0
      ≈ 4.693
```

Ranking ideal sería [3, 2, 1, 0, 0]:

```
IDCG@5 = 3/1.000 + 2/1.585 + 1/2.000 + 0 + 0
       ≈ 3.000 + 1.262 + 0.500
       ≈ 4.762

NDCG@5 ≈ 4.693 / 4.762 ≈ 0.986
```

Excelente ranking: casi óptimo. Un NDCG de 0.6 ya es mediocre; <0.4 es malo.

#### Otras métricas de ranking que vale conocer

- **MAP (Mean Average Precision):** promedio de Precision@k evaluado en cada posición donde hay un relevante. Útil cuando la relevancia es binaria.
- **MRR (Mean Reciprocal Rank):** 1/posición del primer relevante. Útil cuando solo importa la mejor respuesta (búsqueda navegacional, "ir a la app de banco").
- **ERR (Expected Reciprocal Rank):** modela la probabilidad de que el usuario se "satisfaga" en cada posición y se vaya. Más realista que NDCG en algunos contextos.

### 3.4 Cobertura, diversidad y serendipia

Las métricas anteriores miden **relevancia**. Pero un sistema que solo recomienda iPhones cuando buscás "celular" es relevante pero pobre. Estas métricas atacan ese problema.

#### Cobertura de catálogo

```
coverage = |ítems_recomendados_alguna_vez| / |catálogo_total|
```

Calculado sobre una ventana (ej. 30 días). Mide qué porción del catálogo el sistema "expone". En MELI, con catálogos de cientos de millones de ítems, una cobertura del 5% ya es alta.

#### El problema del Long Tail

La distribución de ventas en e-commerce sigue una **ley de potencia**: pocos productos venden mucho, muchos venden poco. El "long tail" son los que venden poco pero, en agregado, representan una fracción significativa del GMV.

Un sistema que solo recomienda los **head items** (top-sellers) tiene CVR alto a corto plazo pero **canibaliza descubrimiento** y aburre al usuario. Métricas para detectarlo:

- **Gini coefficient** sobre la distribución de exposiciones: 0 = perfecta equidad, 1 = un solo ítem se lleva todo.
- **% de impresiones del top-1% del catálogo:** si supera el 50%, hay concentración patológica.
- **Tail coverage:** % de ítems del long tail (definido como ítems fuera del top-X%) que reciben al menos N impresiones.

#### Diversidad intra-lista

Dado un top-K recomendado para un usuario, ¿qué tan distintos son entre sí los ítems? Una métrica común usa la **disimilitud promedio** entre pares:

```
diversity(L) = (1 / (k × (k-1))) × Σ_{i≠j} dist(item_i, item_j)
```

Donde `dist()` puede ser distancia coseno entre embeddings, distancia Jaccard sobre atributos categóricos, etc.

Una recomendación de 10 ítems donde los 10 son "auriculares Sony XM5 negros de distintos vendedores" tiene diversidad pésima. La misma cantidad con distintas marcas, rangos de precio y formatos tiene diversidad alta.

#### Serendipia

**Serendipia** = relevante + inesperado. Un ítem es "serendiposo" si:

- El usuario lo encuentra útil (clickea, compra, lo guarda).
- No era predecible desde su historial (no es trivial).

Una métrica simplificada:

```
serendipity(item, user) = relevance(item, user) × unexpectedness(item, user)
```

Donde `unexpectedness` se mide contra un **modelo baseline trivial** (ej. "lo más popular en su categoría"). Si tu modelo recomienda lo que el baseline ya hubiera recomendado, no estás aportando.

### 3.5 Métricas de deduplicación: el Índice de Jaccard

Un problema clásico de carruseles ("También te puede gustar", "Quienes vieron esto compraron...") es que se solapan. El usuario ve el mismo producto en 3 carruseles distintos.

#### Jaccard

Para dos conjuntos A y B:

```
J(A, B) = |A ∩ B| / |A ∪ B|
```

Valor entre 0 (disjuntos) y 1 (idénticos).

**Aplicación práctica:** dados los carruseles C1, C2, C3 mostrados en la PDP, calcular `J(C1, C2)`, `J(C1, C3)`, `J(C2, C3)` y agregarlas. Un Jaccard promedio > 0.4 entre carruseles distintos es señal de redundancia: el usuario está viendo lo mismo con etiquetas distintas.

#### Cómo se usa como guardrail

En un experimento que sube CTR de carruseles, miramos también:

```
mean_pairwise_jaccard_per_PDP
```

Si sube, significa que el CTR mejoró en parte porque hay más repetición (más oportunidades de clickear el mismo ítem). Eso no es mejora real: es contabilidad inflada.

### 3.6 Métricas online de recomendación

Cuando el modelo está en producción, las métricas que importan se vuelven más simples y más caras de mover:

- **CTR del módulo de recos:** clicks en recos / impresiones del módulo.
- **Add-to-cart rate desde recos:** ATC originados en el módulo.
- **CVR atribuido a recos:** compras donde el último click pre-compra fue desde el módulo.
- **GMV incremental atribuido:** compras que **no hubieran ocurrido** sin el módulo (esto requiere A/B testing real, no atribución last-click).
- **Lift sobre baseline:** (métrica_treatment - métrica_control) / métrica_control.

### 3.7 Ejercicios del Módulo 3

1. **NDCG a mano.** Dado el top-5 [rel=2, rel=0, rel=3, rel=1, rel=0] y un IDCG ideal de [3, 2, 1, 0, 0], calculá DCG@5, IDCG@5 y NDCG@5.
2. **Trade-off precision/recall.** Un equipo de search subió Precision@10 de 0.42 a 0.48, pero Recall@10 cayó de 0.71 a 0.55. ¿Qué argumentos a favor y en contra del cambio podés formular?
3. **Diseño de métricas.** Diseñá un set de 5 métricas offline para evaluar un nuevo ranker de la home de MELI. Justificá por qué cada una es necesaria y qué riesgo cubre que las otras no cubren.

---

## Módulo 4: Dinámicas de Interfaz y Comportamiento del Usuario

Los datos que tu backend manda se renderizan en una UI. Cómo el usuario los percibe define cómo los consume. Ignorar esto invalida análisis enteros.

### 4.1 Sesgo de posición (Position Bias)

**Premisa:** un click en posición 1 no significa lo mismo que un click en posición 20. La posición 1 recibe atención por ser primera, no necesariamente por ser mejor.

#### Modelo de examination

El modelo más simple (Position-Based Model) asume:

```
P(click | item, posición) = P(examinado | posición) × P(relevante | item)
```

`P(examinado | posición)` cae rápido con la posición. Estimaciones de literatura (Google, Yahoo, MELI publica algunas similares) muestran curvas tipo:

| Posición | P(examinado) aprox. |
|---|---|
| 1 | 1.00 |
| 2 | ~0.65 |
| 3 | ~0.45 |
| 5 | ~0.25 |
| 10 | ~0.10 |
| 20 | ~0.04 |

Las curvas dependen del layout (grid vs lista, mobile vs desktop, scroll infinito vs paginado).

#### Por qué importa

1. **Entrenar modelos con clicks crudos sesga el modelo a reforzar lo que ya estaba arriba.** Si tu ranker pone X primero, X recibe clicks, el siguiente entrenamiento lo refuerza, y nunca descubrís alternativas mejores. Es un loop tóxico llamado **feedback loop bias** o **rich-get-richer**.
2. **Comparar CTR entre posiciones es inválido.** Una reco con CTR del 8% en pos. 1 puede ser peor que una con CTR del 5% en pos. 5.

#### Cómo desespigarlo

- **IPS (Inverse Propensity Scoring):** ponderá cada click por 1/P(examinado | posición). Resultado: clicks "lejos" pesan más.
- **Click models avanzados:** Cascade Model, DBN (Dynamic Bayesian Network), que modelan también la probabilidad de "satisfacción" tras click.
- **Randomización (interleaving / swap experiments):** intercambiar ítems entre posiciones para estimar la curva de bias en tu propio sistema.

### 4.2 Métricas en scroll infinito

El scroll infinito (feed de la app de MELI, Instagram, TikTok) rompe muchas premisas del paginado clásico:

- No hay un "fin de página" claro.
- La cantidad de impresiones depende de cuánto scroll hace el usuario.
- El CTR como ratio puede ser engañoso.

#### Curva de decaimiento

En scroll infinito, el CTR por slot decae con el desplazamiento, pero no como en una página estática. La curva tiene típicamente tres zonas:

1. **Above-the-fold (slots 1–5):** CTR alto, similar a paginado.
2. **Cuerpo del feed (5–30):** decaimiento suave, depende de la calidad del ranking.
3. **Cola larga (30+):** CTR muy bajo, dominado por usuarios "exploradores".

#### Métricas específicas

- **Viewable impressions per session:** cuántos ítems vio efectivamente el usuario, no cuántos fueron renderizados.
- **Scroll depth:** mediana y p90 de cuántos slots scrolleó. Si baja, el ranking de los primeros K empeoró.
- **Engagement-per-impression:** clicks o ATC sobre **viewable impressions**, no sobre rendered.
- **Re-engagement:** % de usuarios que vuelven al feed dentro de la sesión.

### 4.3 Impresiones efectivas y viewability

Un ítem en el DOM no es un ítem visto.

#### Definición operativa (estándar IAB)

Un ítem se considera **viewable** si:

- ≥50% de su área está en el viewport,
- durante ≥1 segundo continuo (≥2s para video).

#### Stop-and-stare (tiempo de detención)

Métrica más fina: cuánto tiempo el ítem estuvo dentro del viewport con el scroll detenido.

```
stop_and_stare(item) = Σ (intervalos en que el item está visible y velocidad de scroll < ε)
```

Es buen proxy de **interés sin click**. Útil para entrenar modelos cuando el click es muy raro (ej. ítems caros).

#### Implicancias para el cálculo de CTR

```
CTR_renderizado = clicks / items_renderizados
CTR_visto       = clicks / items_viewable
```

`CTR_visto` es siempre mayor que `CTR_renderizado`. Comparar CTR entre experimentos requiere usar la **misma definición** en ambos brazos. Cambiar de "rendered" a "viewable" puede dar la falsa sensación de mejora del 30% sin cambiar nada del modelo.

### 4.4 Canibalización: el enemigo silencioso

#### Definición

Una recomendación es **canibalizadora** si genera ventas que se hubieran producido igual sin ella. No hay incremento real: solo redistribución de atribución.

#### Ejemplo en MELI

Pongo un módulo "Productos similares" en la PDP de un iPhone. CTR del módulo: 8%. CVR atribuido: 3%. Parece un éxito.

Pero el usuario que clickeó en el iPhone alternativo y lo compró, **probablemente hubiera comprado el iPhone original de todas formas**. El módulo no creó valor, solo movió la compra de un SKU a otro (con el mismo precio promedio, sin cambio en GMV).

#### Cómo medir incrementalidad

La única forma honesta es un **A/B test holdout**: un porcentaje de usuarios **no ve el módulo**. Comparás GMV total (no GMV atribuido) entre treatment y control. Si la diferencia no es estadísticamente significativa, el módulo no incrementa: solo redistribuye.

```
incremental_GMV = GMV_treatment - GMV_control
```

Métricas auxiliares para diagnosticar canibalización:

- **% de compras "redirigidas":** sesiones donde el usuario llegó a una PDP con intención clara y terminó comprando otro producto del módulo.
- **Cross-category vs same-category attribution:** cuando la reco redirige dentro de la misma categoría, hay más riesgo de canibalización; cuando redirige a una categoría complementaria, suele haber incrementalidad real (cross-sell genuino).

### 4.5 Otros sesgos importantes

- **Selection bias:** los usuarios que ven la feature no son aleatorios (ej. solo usuarios premium). Comparar contra todos invalida resultados.
- **Survivorship bias:** mirar solo usuarios que completaron el embudo te oculta los que abandonaron por la propia feature.
- **Novelty effect:** una feature nueva sube métricas en la primera semana solo por ser nueva, después regresa. Por eso los experimentos largos > 2 semanas son más confiables.
- **Primacy effect:** lo opuesto: usuarios viejos rechazan cambios al principio y luego se adaptan. Las métricas mejoran con el tiempo.

### 4.6 Ejercicios del Módulo 4

1. **Cálculo de IPS.** Un ítem recibió 100 clicks en posición 1 (P(examinado)=1.0) y 30 clicks en posición 5 (P(examinado)=0.25). ¿Cuál es su "click count corregido por IPS"? ¿Cuál de los dos sugiere más relevancia real?
2. **Auditoría de viewability.** Tu nuevo carrusel infinito muestra CTR del 12% (frente a 7% del paginado anterior). El equipo celebra. ¿Qué pedirías ver para confirmar que es mejora real?
3. **Detección de canibalización.** Diseñá el experimento mínimo para medir si el módulo "Productos relacionados" en PDP es incremental para GMV. ¿Cuál es el grupo control? ¿Qué métrica primaria usás?

---

## Módulo 5: Experimentación Continua y A/B Testing

La consolidación. Acá unificamos todo: hipótesis, instrumentación, métricas, guardrails, decisión.

### 5.1 Arquitectura de un sistema de A/B testing

Un sistema de experimentación a escala MELI tiene estos componentes:

```
┌────────────────────────────────────────────────────────┐
│                   Experiment Console                   │
│  (configurar experimento, KPIs, ramp-up, allocation)   │
└──────────────────┬─────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────────────────┐
│        Assignment Service (deterministic hashing)      │
│  bucket = hash(user_id + experiment_id) mod N          │
└──────────────────┬─────────────────────────────────────┘
                   │
       ┌───────────┴────────────┐
       ▼                        ▼
┌─────────────┐         ┌─────────────┐
│  Backend A  │         │  Backend B  │
│  (control)  │         │ (treatment) │
└──────┬──────┘         └──────┬──────┘
       │                       │
       └──────────┬────────────┘
                  ▼
       ┌──────────────────────┐
       │   Event Pipeline     │
       │  (con bucket label)  │
       └──────────┬───────────┘
                  ▼
       ┌──────────────────────┐
       │  Stats Engine        │
       │  (compute lifts,     │
       │   p-values, CIs)     │
       └──────────────────────┘
```

#### Asignación determinística

La regla fundamental: **mismo usuario, mismo bucket, durante toda la duración del experimento**. Asignaciones aleatorias por request producen contaminación.

```
bucket = hash(user_id + experiment_salt) mod 100
if bucket < 50: control
else:           treatment
```

El `experiment_salt` evita que dos experimentos con la misma estructura caigan en los mismos buckets (problema de **correlación de experimentos**).

#### Allocation y ramp-up

Nadie lanza un experimento al 50/50 al toque. La práctica habitual:

1. **1% / 99% (smoke test):** ¿no rompe nada catastróficamente?
2. **5% / 95% (canary):** ¿guardrails estables?
3. **10–25%:** acumular datos para significancia.
4. **50% / 50%:** corrida estándar para análisis.
5. **Ramp-up gradual a 100%:** después de decidir aceptar.

#### Mutual exclusion y experimentation layers

Cuando hay decenas de experimentos simultáneos, **interactúan**. Solución estándar (Google "Overlapping Experiments"):

- Los experimentos viven en **capas** (layers).
- Dentro de una misma capa son mutuamente excluyentes (un usuario está en uno solo).
- Capas distintas pueden superponerse para usuarios.

Por ejemplo: una capa "ranking", otra "pricing", otra "UI". Un usuario puede estar en treatment de las tres simultáneamente.

### 5.2 Estadística pragmática

No vas a derivar fórmulas. Tenés que entender qué hace cada cosa y cuándo te miente.

#### La pregunta central

Tu experimento muestra: control CVR = 5.20%, treatment CVR = 5.35%. **¿Es real o es ruido?**

#### p-value: el papel y los límites

El **p-value** es la probabilidad de observar una diferencia **al menos tan grande como la observada**, asumiendo que la **hipótesis nula** (no hay diferencia real) es cierta.

- p < 0.05 (convención): "estadísticamente significativo".
- p < 0.01: más conservador; necesario en sistemas críticos o múltiples comparaciones.

**Lo que p-value NO dice:**

- No dice "la probabilidad de que el efecto sea real" (ese es un mal uso clásico).
- No dice nada sobre la magnitud del efecto.
- p < 0.05 con n enorme puede capturar diferencias triviales (1 basis point) que no mueven el negocio.

#### Tamaño de muestra y poder estadístico

El **poder estadístico** (1 − β) es la probabilidad de detectar un efecto real cuando existe. Convención: 80% de poder.

Para diseñar un experimento, necesitás definir antes:

- **MDE (Minimum Detectable Effect):** el efecto más pequeño que querés detectar (ej. +0.5% CVR relativo).
- **α (false positive rate):** típicamente 0.05.
- **β (false negative rate):** típicamente 0.20 (poder 80%).
- **σ:** desviación estándar de la métrica (la sacás de datos históricos).

Una fórmula aproximada para tamaño de muestra por brazo:

```
n ≈ 16 × (σ² / Δ²)
```

donde Δ es el MDE absoluto. La constante 16 corresponde a α=0.05, β=0.20.

**Implicancia práctica.** Detectar un lift del 0.1% en CVR puede requerir decenas de millones de sesiones. Detectar un lift del 5% requiere muchísimas menos. Antes de correr, **hacé el cálculo**. Si tu tráfico no alcanza, el experimento está muerto al nacer.

#### Intervalos de confianza

Más informativos que el p-value. Un IC del 95% para el lift te da el rango plausible:

- Lift = +1.2%, IC95% = [+0.4%, +2.0%]: efecto positivo, magnitud incierta pero acotada.
- Lift = +1.2%, IC95% = [-0.3%, +2.7%]: el cero está adentro, no es significativo.

Reportar **siempre** el IC, no solo el p-value.

#### Tests apropiados según tipo de métrica

| Tipo de métrica | Test típico |
|---|---|
| Proporción (CVR, CTR) | z-test de dos proporciones, chi-cuadrado |
| Promedio (AOV, latencia) | t-test de Welch (no asume varianzas iguales) |
| Promedio en distribuciones muy sesgadas (GMV/usuario) | bootstrap, transformación log, Mann-Whitney U |
| Conteos (ítems vistos) | regresión Poisson |

**Cuidado con métricas de razón** (ej. CVR = compras/sesiones donde sesiones también es variable): requieren **delta method** o bootstrap, no se pueden tratar como una proporción simple.

### 5.3 Errores comunes y sesgos al leer dashboards

#### Peeking (mirar antes de tiempo)

Mirar el p-value todos los días e "frenar cuando da significativo" infla la tasa de falsos positivos del 5% a >30%. Mitigaciones:

- **Tamaño de muestra fijado a priori, mirar al final.**
- **Sequential testing / always valid p-values:** técnicas (mSPRT, group-sequential designs) que permiten mirar continuamente sin inflar α.

#### Multiple comparisons

Si testeás 20 métricas a α=0.05, esperás 1 falso positivo solo por azar. Correcciones:

- **Bonferroni:** dividir α por número de tests. Conservador.
- **Benjamini-Hochberg (FDR):** controla la tasa de falsos descubrimientos. Menos conservador, más adecuado para muchas métricas exploratorias.
- **Pre-registrar la métrica primaria:** una sola métrica para decidir, las demás son "supporting evidence".

#### Simpson's paradox

Un lift positivo agregado puede ocultar lifts negativos en cada subgrupo, si la mezcla cambia entre brazos. Ejemplo: el experimento subió CVR en agregado, pero porque atrajo más sesiones móviles (que tienen CVR estructuralmente más alto). En cada plataforma, el CVR cayó.

Mitigación: **siempre mirar segmentado** (mobile/desktop, nuevos/recurrentes, países, top-categorías).

#### Sample Ratio Mismatch (SRM)

Si configuraste 50/50 pero los buckets observados son 50.4/49.6 con n=10M, hay un problema de asignación, no es ruido. Toda métrica del experimento queda contaminada. **Test obligatorio**: chi-cuadrado contra la asignación esperada. Si SRM es significativo, el experimento se descarta.

#### Novelty y primacy

- Mirá la métrica **a lo largo del tiempo**, no solo el agregado.
- Experimentos < 2 semanas son sospechosos por novelty.
- Si la métrica decae con el tiempo, probable novelty.
- Si la métrica crece, probable primacy o aprendizaje.

#### Sesgo de selección por instrumentación

Si el cambio se aplica solo a usuarios con cierta versión de app, comparás "treatment en app v12" vs "control en app v10–v12". Diferencia técnica, no del cambio. Mitigación: comparar treatment en v12 contra control en v12.

### 5.4 Interleaving: comparar dos rankings sin trade-off de poder

A/B clásico tiene un costo: el 50% de tu tráfico ve el peor ranking. Para experimentos de ranking, el **interleaving** es más eficiente.

#### Idea base

En lugar de mostrar al usuario A el ranking del modelo A o el del modelo B, **se mezcla**: el usuario ve una lista única, intercalando ítems de ambos rankings, y se atribuye cada click al modelo "dueño" del ítem.

#### Team Draft Interleaving

Análogo a "armar equipos en el patio del colegio":

1. Los modelos A y B producen rankings R_A y R_B.
2. Se sortea quién empieza.
3. El que empieza pone su top-1 (el primero de su lista que aún no esté en la mezcla); luego el otro pone el suyo; alternancia.
4. La lista final es la mezcla; cada slot tiene asociado el "equipo dueño".

Cuando el usuario clickea, el click cuenta para el equipo que puso ese ítem.

#### Por qué es más sensible

- Cada usuario aporta señal a **ambos** modelos simultáneamente.
- Reduce la varianza al eliminar diferencias entre usuarios (el mismo usuario es su propio control).
- Requiere ~10–100× menos tráfico que A/B para detectar diferencias de ranking equivalentes.

#### Limitaciones

- Solo aplica cuando la salida es una **lista ordenada de ítems homogéneos** (search, recos).
- No aplica si los modelos cambian otras cosas (UI, latencia).
- Mide preferencia relativa (A>B), no impacto en métricas downstream (CVR, GMV).
- Requiere ítems "intercambiables": no funciona si A muestra productos y B muestra ads.

#### Cuándo usar cada uno

| Situación | Método recomendado |
|---|---|
| Cambio profundo (UI, modelo nuevo, layout) | A/B clásico |
| Optimización de ranking ítem-vs-ítem | Interleaving |
| Validación final pre-rollout | A/B clásico (necesitás CVR/GMV) |
| Iteración rápida de modelos de retrieval/ranking | Interleaving |

### 5.5 Lectura de un experimento: marco de decisión

Cuando llega el dashboard final, el orden mental es:

1. **Validez:** ¿hay SRM? ¿hay bug de instrumentación? ¿se respetó la asignación?
2. **Métrica primaria:** ¿se movió con significancia? ¿en la dirección esperada? ¿con magnitud relevante?
3. **Guardrails:** ¿alguno se rompió?
4. **Métricas secundarias:** ¿confirman la teoría del cambio o contradicen?
5. **Segmentos:** ¿el efecto es consistente o concentrado?
6. **Estabilidad temporal:** ¿persistió las últimas 2 semanas o decae?
7. **Costo / riesgo del rollback:** ¿qué pasa si lo deployamos al 100% y resulta ser ruido?

La decisión final no es siempre "rollout / revert". Hay opciones intermedias:

- **Hold:** dejar al X% mientras se investiga un guardrail dudoso.
- **Iterar:** treatment ganó pero no como esperábamos; se rediseña una v2.
- **Rollout segmentado:** solo a la población donde hay efecto claro.
- **Shadow:** correr en paralelo sin servir al usuario, para más datos sin riesgo.

### 5.6 Ejercicios del Módulo 5

1. **Sample size.** Para detectar un lift relativo del 1% en CVR, con CVR base del 5% y n=10M sesiones por brazo, ¿podemos hacerlo? Asumí σ² ≈ p(1-p) para proporciones.
2. **Interpretación.** Lift en CVR = +0.4%, p = 0.03, IC95% = [+0.05%, +0.75%]. Lift en GMV = -0.6%, p = 0.12, IC95% = [-1.4%, +0.2%]. ¿Qué decisión recomendás y por qué?
3. **Diseño de capa.** Tu equipo va a probar simultáneamente: (a) nuevo ranker en SRP, (b) nuevo modelo de cross-sell en cart, (c) nuevo color del botón "comprar". ¿En qué capas ponés cada uno y por qué?

---

## Módulo 6: Proyecto Final Integrador

Este módulo es la prueba. Te ponemos en el lugar de un Senior Software Engineer de un equipo de plataforma de recomendaciones de MELI.

### 6.1 El caso

Tu equipo es dueño del servicio que potencia el carrusel **"Quienes vieron este producto también compraron"** (en adelante, *QVC*) que aparece en cada PDP. El servicio actual:

- Está construido con un **co-visitation model**: dado el ítem visto, devuelve los N ítems más comprados por usuarios que también vieron este ítem.
- Tiene 5 años. Sin reentreno automático. Tabla materializada cada 6 horas.
- Latencia p95 = 80ms, p99 = 180ms. Stable.
- Cobertura del catálogo bajo el módulo: 4.2%. Concentrado en heads.
- Aporta el 7% del GMV total atribuido por last-click.

Hace tres meses, el equipo de ML construyó un nuevo modelo:

- **Two-tower neural retriever + LightGBM reranker**, entrenado diariamente con los últimos 30 días de eventos.
- Latencia esperada en producción: p95 = 140ms, p99 = 280ms.
- En offline, NDCG@10 sube de 0.41 a 0.58. Cobertura sube a 11.3%.
- Diversidad intra-lista (Jaccard promedio) baja de 0.62 a 0.34 (más diverso).

Tu tarea: **diseñar y planificar el experimento de rollout**. El plan se va a presentar al staff engineer del equipo y al PM. Tenés que entregar:

1. **Hipótesis técnica del experimento.**
2. **KPIs:** 1 primaria + 2 secundarias + 2 guardrails.
3. **Criterios de éxito y aborto.**
4. **Plan de allocation y duración.**
5. **Análisis de un set de resultados simulados con datos contradictorios.**
6. **Decisión ejecutiva.**

### 6.2 Modelo de entrega

#### 6.2.1 Hipótesis

> *"Reemplazar el modelo de co-visitation por el two-tower + reranker mejorará la calidad de las recomendaciones del módulo QVC. Esperamos un aumento del CVR del módulo (clicks → compras del ítem recomendado) de al menos +3% relativo, impulsado por el aumento de NDCG@10 observado offline (+41% relativo). El aumento de cobertura del catálogo expone más long-tail, lo cual debería reflejarse en un aumento del AOV agregado por mayor cross-sell entre categorías. Los costos de latencia adicionales (+60ms p95) son aceptables siempre que no degraden p99 de la PDP completa más allá de +5%."*

Notar:

- **Direccional** (sube CVR, sube AOV).
- **Cuantificada** (MDE = +3% relativo en CVR).
- **Mecanística** (explica *por qué* esperamos el cambio).
- **Acotada por riesgo** (la condición de latencia está explícita).

#### 6.2.2 KPIs

**Métrica primaria (1):**

- **CVR atribuido al módulo QVC** = compras donde el último click del usuario antes de la compra fue dentro del módulo QVC, sobre impresiones viewable del módulo.
- MDE: +3% relativo.
- Test: z-test de dos proporciones; con bootstrap como sanity check.

**Métricas secundarias (2):**

- **Cobertura del catálogo expuesta por QVC** (% de ítems del catálogo activo que aparecieron al menos una vez en QVC en el período del experimento). Esperada al alza.
- **Diversidad de categorías por sesión:** promedio de categorías distintas representadas en los QVC mostrados al usuario en una sesión. Esperada al alza.

**Métricas guardarraíl (2):**

- **p99 de latencia de la PDP completa** (no solo el módulo). Umbral de aborto: +5% sostenido por 24h, p < 0.01.
- **GMV total por usuario expuesto a PDPs:** queremos asegurar que el cambio no canibaliza compras. Umbral de aborto: caída relativa > 0.5% con p < 0.05.

(Notar: agregamos GMV como guardrail, no como métrica primaria. La primaria mide eficiencia del módulo; el guardrail mide que la mejora no venga a costa de canibalizar el resto del checkout.)

**Métricas de monitoreo (no decisorias, pero observadas):**

- Tasa de fallback del módulo (esperamos que suba un poco al inicio por cold start).
- Distribución de impresiones por percentil del catálogo (¿estamos exponiendo cola larga o solo desplazando heads?).
- Tasa de error 5xx del servicio.

#### 6.2.3 Criterios de éxito y aborto

**Éxito (rollout al 100%):**

- Métrica primaria sube ≥ +3% relativo, p < 0.05, IC95% no toca el 0.
- Ningún guardrail violado.
- Estabilidad temporal: efecto persiste en las últimas 2 semanas del experimento.
- Sin SRM detectado.

**Aborto inmediato:**

- p99 de PDP > +5% con p < 0.01 sostenido 24h.
- Tasa de 5xx del servicio > 0.5%.
- GMV por usuario en treatment cae > 1% con p < 0.01.

**Hold / decisión humana:**

- Métrica primaria sube pero < +3% (entre +1% y +3%).
- GMV cae entre 0.1% y 0.5% (no significativo, pero direccional negativo).
- Cobertura sube pero AOV no se mueve (la teoría no se confirma del todo).

#### 6.2.4 Plan de rollout

| Fase | Duración | Allocation | Objetivo |
|---|---|---|---|
| Smoke | 2 días | 1% / 99% | Validar instrumentación, ausencia de errores fatales. |
| Canary | 5 días | 5% / 95% | Validar guardrails de performance. |
| Power-up | 14 días | 50% / 50% | Acumular muestra para significancia en métrica primaria. |
| Hold (si rollout) | 7 días | 90% / 10% (10% holdout) | Confirmar estabilidad, detectar regresiones tardías. |
| Rollout total | — | 100% | Cierre. |

**Cálculo de tamaño de muestra (sketch):** con CVR base del módulo ~3.5%, σ² ≈ p(1-p) ≈ 0.034, MDE absoluto = 0.105pp (3% relativo), n ≈ 16 × 0.034 / 0.000110 ≈ 4.9M de impresiones por brazo. Con 200M impresiones/día del módulo, se cubre fácil en la fase Power-up.

#### 6.2.5 Análisis de resultados simulados

Después de 14 días al 50/50 llega este reporte:

| Métrica | Control | Treatment | Lift | p-value | IC95% |
|---|---|---|---|---|---|
| CTR del módulo | 8.20% | 9.05% | +10.4% | <0.001 | [+8.5%, +12.3%] |
| CVR del módulo | 3.51% | 3.42% | -2.6% | 0.04 | [-5.0%, -0.2%] |
| Cobertura | 4.2% | 12.1% | — | — | — |
| Diversidad categorías/sesión | 1.41 | 1.78 | +26% | <0.001 | [+22%, +30%] |
| AOV agregado | $42.10 | $42.30 | +0.5% | 0.31 | [-0.4%, +1.4%] |
| GMV por usuario | $5.81 | $5.79 | -0.3% | 0.42 | [-1.0%, +0.4%] |
| p99 PDP | 540ms | 568ms | +5.2% | <0.001 | [+4.4%, +6.0%] |
| Tasa de 5xx | 0.18% | 0.21% | +16.7% | 0.02 | [+3%, +30%] |

**¿Qué pasa acá?** Dato a dato:

- **Sube el CTR significativamente.** El nuevo modelo atrae más clicks. Coherente con el aumento de NDCG offline.
- **Baja el CVR del módulo.** Atrae clicks, pero los clicks convierten peor. Posibilidades: (a) el modelo recomienda ítems más diversos pero menos relevantes a la intención de compra; (b) está exponiendo long-tail con stock bajo o reviews flojos; (c) el reranker está sobreoptimizando para CTR sin considerar señales de compra.
- **Sube la cobertura y la diversidad.** Era la teoría. Cumple lo prometido.
- **AOV y GMV por usuario, planos.** No hay mejora real downstream.
- **p99 de la PDP cruza el umbral de aborto del 5%.** Y la tasa de 5xx subió significativamente.

#### 6.2.6 Decisión ejecutiva

> **Recomendación: NO hacer rollout. Volver a iteración.**

**Justificación:**

1. **Métrica primaria fallida en dirección.** El CVR del módulo, que era nuestra apuesta, **bajó**. La hipótesis ("mejor NDCG offline → mejor CVR online") no se sostuvo. Esta es la falla más importante: cuando la teoría se rompe, no se rescata el experimento por las métricas que sí mejoraron.
2. **Guardrail de performance violado.** p99 +5.2% supera el umbral predefinido. Aunque sea modesto, fue un compromiso explícito.
3. **Guardrail de error rate violado.** Tasa de 5xx +16.7% relativa indica un problema operacional real con el nuevo servicio, probablemente bajo carga.
4. **Sin compensación en métricas downstream.** AOV y GMV están planos. La teoría de que mayor diversidad iba a generar incrementalidad por cross-sell **no se materializó**. Las mejoras en cobertura y diversidad son métricas de proceso, no de impacto.

**Plan de iteración propuesto:**

- **Investigar la caída de CVR.** Hipótesis: el reranker fue entrenado contra clicks, no compras. Reentrenar con label compuesto que pondere compras 5–10× más que clicks.
- **Reducir el costo de latencia.** Cuantización del modelo, batching de inferencia, cache de embeddings de ítems populares. Apuntar a paridad de p99 (<+1%).
- **Investigar los 5xx.** ¿Timeout en la cola de inferencia? ¿OOM en hosts?
- **Re-correr el experimento** con la v2 del modelo, mismas reglas, mismo MDE.

**Lo que NO hacemos:**

- No deployamos "porque sube CTR" (CTR no es métrica de éxito; era una métrica de monitoreo).
- No deployamos "porque sube cobertura" (cobertura sin impacto en GMV es vanity).
- No subimos el umbral del guardrail post-hoc para que el experimento "pase". Eso destruye la confianza en el sistema de experimentación.

### 6.3 Rúbrica de autoevaluación

Para considerar terminado el curso, deberías poder defender, sin abrir notas, que tu plan:

- [ ] Conecta la mejora técnica con un mecanismo de impacto en GMV/CVR/AOV.
- [ ] Tiene una métrica primaria única, definida con precisión (numerador, denominador, ventana).
- [ ] Tiene guardrails que cubren performance, errores y canibalización.
- [ ] Define MDE y calcula tamaño de muestra antes de empezar.
- [ ] Tiene reglas de aborto definidas a priori (no decididas mirando los resultados).
- [ ] Distingue entre métricas de proceso (CTR, cobertura) y de impacto (GMV, CVR final).
- [ ] Especifica cómo lidiar con resultados contradictorios.
- [ ] Hace una recomendación explícita (rollout / iterar / abortar) con justificación.

Si todos los puntos están cubiertos, sos un Product Engineer funcional. La maestría real llega después, con cinco a diez experimentos donde algo sale raro y aprendés a leer entre líneas.

---

## Glosario rápido

- **ATC:** Add-to-Cart, agregar al carrito.
- **AOV:** Average Order Value, ticket promedio.
- **CTR:** Click-Through Rate, tasa de clicks.
- **CVR:** Conversion Rate, tasa de conversión.
- **DCG / NDCG:** Discounted Cumulative Gain / Normalized DCG, métricas de ranking.
- **FDR:** False Discovery Rate.
- **GMV:** Gross Merchandise Volume, volumen bruto de mercadería.
- **IPS:** Inverse Propensity Scoring, corrección de sesgos por exposición.
- **MAP:** Mean Average Precision.
- **MDE:** Minimum Detectable Effect, efecto mínimo detectable.
- **MRR:** Mean Reciprocal Rank.
- **PDP / VIP:** Product Detail Page / View Item Page (jerga MELI), página de producto.
- **SRM:** Sample Ratio Mismatch, desbalance en la asignación de buckets.
- **SRP:** Search Results Page, página de resultados de búsqueda.
- **TTI:** Time to Interactive.
- **VIP:** ver PDP.
- **p50/p95/p99:** percentiles de latencia.

---

*Fin del curso. Si llegaste hasta acá leyendo y haciendo los ejercicios: ya no te van a vender un dashboard con un número grande sin que pidas ver el denominador.*
