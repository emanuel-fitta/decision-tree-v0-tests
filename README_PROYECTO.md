# Guía del Proyecto: Motor de Recomendación de Estrategias de Cobranza

> **Para quién es este documento:** Líderes de negocio, gerentes de producto, analistas de cobranza y cualquier persona que quiera entender qué hace este sistema, por qué existe y cómo funciona — sin necesidad de saber programación.

---

## ¿Qué problema resuelve este proyecto?

Cuando una persona tiene una deuda en mora, el equipo de cobranza puede contactarla de distintas formas: llamadas, mensajes, descuentos, quitas parciales, etc. Llamamos a cada una de estas formas un **tratamiento** o **estrategia**.

El problema clásico es que **el mismo tratamiento no funciona igual para todos los clientes.** Un cliente con deuda pequeña y buen historial puede responder muy bien a un recordatorio simple, mientras que otro con deuda alta y varios meses de atraso puede necesitar una propuesta de quita para reactivarse.

Hasta ahora, la decisión de qué estrategia aplicar a quién se tomaba de forma general — el mismo tratamiento para todos, o segmentaciones manuales basadas en criterios simples. **Este proyecto automatiza esa decisión usando datos.**

---

## ¿Qué hace el sistema en términos simples?

Imagina que acabas de terminar un experimento de cobranza donde probaste 3 o 4 estrategias distintas con grupos de clientes al azar (como un A/B test). El sistema:

1. **Analiza los resultados del experimento** — ¿cuántos clientes se "curaron" (pagaron) en cada grupo?
2. **Aprende qué características del cliente predicen el éxito de cada estrategia** — ¿los clientes con más días de atraso responden mejor a la quita del 50%? ¿Los clientes con deuda menor a $X responden mejor a un mensaje simple?
3. **Construye reglas claras y auditables** — "Si el cliente tiene más de 90 días de mora Y una deuda mayor a $10,000, recomienda la estrategia A. Si no, recomienda la estrategia B."
4. **Aplica esas reglas a toda la cartera activa** — para cada cliente que hoy tiene una deuda, el sistema dice: "para este cliente, la mejor estrategia es X."

El resultado final es una tabla con todos los clientes y la estrategia recomendada para cada uno, lista para ser usada en las operaciones de cobranza.

---

## La idea detrás de los modelos

### ¿Qué es un "modelo" en este contexto?

Un modelo es un programa que aprende patrones a partir de datos históricos y los usa para hacer predicciones sobre clientes nuevos. Este proyecto usa dos tipos de modelos que trabajan juntos.

---

### Modelo 1: El que predice si un cliente va a pagar

El primer modelo aprende a responder la pregunta: **"¿Qué tan probable es que este cliente específico pague su deuda?"**

Para aprenderlo, observa miles de casos pasados donde sabemos qué pasó: clientes con ciertas características (días de atraso, monto de deuda, tipo de producto, historial crediticio, etc.) que sí pagaron o no pagaron. El modelo detecta patrones y aprende, por ejemplo, que clientes con pocas deudas simultáneas y menos días de mora tienden a pagar más.

A la probabilidad resultante la llamamos **P(cura)** — la probabilidad de que el cliente se "cure" (pague).

> **Ejemplo:** Un cliente con 30 días de atraso, una sola deuda y buen historial puede tener un P(cura) de 85%. Otro con 180 días de atraso y múltiples deudas puede tener un P(cura) de 12%.

---

### Modelo 2: El árbol de decisión (la "mente" del sistema)

El segundo modelo, el **árbol de decisión**, es la pieza central del proyecto. Su trabajo es responder: **"¿Para este tipo de cliente, qué estrategia maximiza la probabilidad de pago?"**

Un árbol de decisión es exactamente lo que su nombre indica: una serie de preguntas encadenadas, como las que haría un analista experto. Por ejemplo:

```
¿Tiene más de 90 días de mora?
├── SÍ → ¿Su deuda supera $15,000?
│         ├── SÍ → Recomendación: Quita del 50%
│         └── NO → Recomendación: Quita del 20%
└── NO → ¿Tiene más de una deuda simultánea?
          ├── SÍ → Recomendación: Gestión suave (soft)
          └── NO → Recomendación: Control (sin descuento)
```

La gran ventaja del árbol es que sus reglas son **completamente legibles y explicables** — cualquier persona puede seguir la lógica y entender por qué el sistema recomendó una estrategia específica para un cliente.

---

### ¿Cómo aprende el árbol qué estrategia es mejor?

El árbol no inventa las reglas — las aprende de los datos del experimento. El proceso es:

1. **Agrupa clientes similares** (por características como días de mora, monto, tipo de deuda).
2. **Para cada grupo, compara las tasas de cura** entre las distintas estrategias usadas en el experimento.
3. **Elige la estrategia que tuvo mayor tasa de cura** en ese grupo, ajustando estadísticamente para asegurarse de que la diferencia no sea coincidencia.
4. **Repite** hasta construir un árbol con la profundidad definida por el usuario.

---

### Ruta A vs Ruta B: ¿dos caminos al mismo destino?

El sistema tiene dos "modos de operación" que elige automáticamente según la calidad de los datos del experimento:

| | Ruta A — Causal | Ruta B — Predictiva |
|---|---|---|
| **¿Cuándo se usa?** | Cuando el experimento tiene señal limpia (lo normal) | Cuando el experimento tiene señal muy fuerte — puede indicar sesgo o fuga de datos |
| **¿Qué hace?** | Calcula directamente el *efecto incremental* de cada tratamiento (cuánto mejora sobre no hacer nada) | Predice la probabilidad de pago incluyendo el tratamiento como variable explicativa |
| **Ventaja** | Más rigurosa causalmente | Puede aprovechar señales más complejas |
| **En lenguaje simple** | "¿Cuánto *adicional* paga gracias a esta estrategia?" | "¿Qué tan probable es que pague si le aplicamos esta estrategia?" |

> **Para el negocio:** Ambas rutas producen el mismo tipo de resultado — una recomendación de estrategia por cliente. La diferencia es técnica y el sistema la maneja automáticamente.

---

## Las características del cliente que usa el sistema

El sistema analiza múltiples variables de cada cliente para tomar decisiones. Estas son las principales categorías:

| Categoría | Ejemplos de variables |
|---|---|
| **Antigüedad de la deuda** | Días de atraso al inicio del experimento |
| **Monto** | Saldo total de la deuda |
| **Comportamiento crediticio** | Número de deudas simultáneas en el mercado, saldo total en el sistema crediticio |
| **Historial de pagos** | Si el cliente había pagado antes en experimentos anteriores, historial de recurrencia |
| **Tipo de deuda** | Clasificación de la mezcla de deudas (solo tarjeta de crédito, mezcla de productos, etc.) |
| **Segmento de riesgo** | Banda de días de atraso al cuarto día (band_day4) |
| **Probabilidad base** | El P(cura) calculado por el Modelo 1 |

---

## Los parámetros (widgets): cómo configurar el sistema

El sistema tiene **18 parámetros** que el usuario puede ajustar antes de ejecutarlo. Aquí se explica cada grupo en lenguaje de negocio:

---

### Grupo 1: ¿Con qué datos trabajamos?

Estos parámetros le dicen al sistema de dónde tomar los datos del experimento.

| Parámetro | ¿Qué configura? | Ejemplo |
|---|---|---|
| **Tabla de características** | La base de datos con las variables de cada cliente | `usr.coll_engagement.decisions_tree_features` |
| **Tablas del experimento** | La(s) base(s) donde están los resultados del A/B test | `usr.coll_engagement.frequency_short` |
| **Todas las variantes** | Los nombres de cada estrategia probada en el experimento | `control, reduce-20pct, reduce-50pct, soft` |
| **Variante control** | El nombre del grupo de control (sin tratamiento especial) | `control` |
| **Columna de tratamiento** | Cómo se llama la columna que indica qué estrategia recibió cada cliente | `treatment` |
| **Fecha de inicio** | Nombre de la columna con la fecha en que comenzó el experimento para cada cliente | `activation_date` |
| **Fecha de fin** | Nombre de la columna con la fecha de cierre del experimento | `experiment_end_date` |

---

### Parámetro especial: Días extra de observación (`buffer_days`)

> **¿Qué hace?** Extiende la ventana de tiempo en que se considera que un cliente "curó". Por defecto es 0 (solo dentro del período del experimento).

**¿Por qué importa?** Algunos clientes pagan con demora — quizás acordaron un pago al final del mes y el experimento cerró antes de que pagaran. Aumentar este parámetro permite capturar esos pagos tardíos.

**Riesgo:** Si se extiende demasiado, se empiezan a contar pagos que no fueron causados por la estrategia del experimento. Se recomienda probar con 7, 14 o 30 días según el tipo de deuda.

---

### Grupo 2: ¿A qué clientes aplicamos el análisis?

Estos filtros opcionales permiten correr el análisis solo para un subconjunto de clientes sin necesidad de modificar los datos.

| Parámetro | ¿Qué hace? | Ejemplo de uso |
|---|---|---|
| **Columna de tipo de persona** | Filtra por tipo de cliente | Solo personas físicas (`PF`) |
| **Valor de tipo de persona** | El valor específico a filtrar | `PF`, `PM`, `person` |
| **Columna de producto** | Filtra por tipo de producto | Solo tarjetas de crédito |
| **Valor de producto** | El valor específico | `credit_card`, `lending` |

> **Si se dejan en blanco:** El análisis incluye todos los clientes y productos del experimento.

---

### Grupo 3: ¿Qué tan detallada queremos la segmentación?

Estos parámetros controlan cuántos grupos de clientes se crean y qué tan riguroso es el análisis.

---

#### Modo de ejecución (`execution_mode`)

Controla la velocidad vs. precisión del análisis.

| Opción | Tiempo aproximado | ¿Cuándo usarlo? |
|---|---|---|
| **fast** | 10–20 minutos | Exploración inicial, pruebas rápidas |
| **standard** | 30–60 minutos | Análisis habitual de experimentos |
| **max** | 2–4 horas | Análisis final antes de implementar una política |

> **Regla de oro:** Usa `fast` para entender los datos, `standard` para el análisis regular, y `max` solo cuando vayas a tomar una decisión de negocio basada en los resultados.

---

#### Granularidad de segmentación (`segmentation_granularity`)

Controla cuántos grupos distintos de clientes crea el árbol de decisión.

| Opción | Máximo de grupos | ¿Cuándo usarlo? |
|---|---|---|
| **Muy simple (Profundidad 2)** | 4 grupos | Presentaciones ejecutivas, auditorías rápidas |
| **Balanceado (Profundidad 3)** | 8 grupos | **Recomendado para la mayoría de experimentos** |
| **Detallado (Profundidad 4)** | 16 grupos | Carteras grandes (>1 millón de clientes) con señal fuerte |
| **Avanzado (Profundidad 5)** | 32 grupos | Solo investigación — riesgo alto de sobreajuste |

> **¿Qué es sobreajuste?** Cuando el modelo aprende demasiado bien los datos históricos y empieza a tomar decisiones basadas en ruido en lugar de patrones reales. Es como memorizar las respuestas de un examen sin entender el tema — funciona en ese examen específico pero falla en uno diferente.

---

#### Tamaño mínimo de segmento (`min_segment_pct`)

Define el porcentaje mínimo de clientes que debe tener cada grupo para ser válido.

| Valor | Clientes mínimos (en 1M de cartera) | Uso recomendado |
|---|---|---|
| 1% | 10,000 | Carteras muy grandes con señal muy fuerte |
| **2% (defecto)** | **20,000** | **Recomendado para la mayoría de casos** |
| 3% | 30,000 | Carteras medianas |
| 5% | 50,000 | Carteras pequeñas (<300k clientes) |
| 10% | 100,000 | Datasets muy pequeños o análisis exploratorio |

> **¿Por qué importa?** Un grupo de solo 50 clientes no tiene suficiente información estadística para decir con confianza que una estrategia es mejor que otra. Este parámetro evita que el sistema cree segmentos tan pequeños que sus conclusiones sean poco confiables.

---

#### Nivel de confianza para reportes (`confidence_level`)

Filtra qué recomendaciones aparecen en el reporte ejecutivo final.

| Opción | ¿Qué muestra? | ¿Cuándo usarlo? |
|---|---|---|
| **Any** | Todas las recomendaciones, incluso las inciertas | Exploración, investigación |
| **Medium+ (defecto)** | Solo recomendaciones con confianza media o alta | Análisis estándar |
| **High only** | Solo recomendaciones con muy alta certeza estadística | Antes de implementar en producción |

---

#### Mostrar visualización del árbol (`show_tree_plot`)

| Opción | Efecto |
|---|---|
| **Yes (defecto)** | Genera una imagen visual del árbol de decisión con todas sus ramas y reglas |
| **No** | Omite la imagen (útil cuando se ejecuta automáticamente sin que nadie esté viendo) |

---

#### Bootstrap de estabilidad (`run_bootstrap`)

| Opción | Tiempo adicional | ¿Qué mide? |
|---|---|---|
| **No (defecto)** | 0 minutos | — |
| **Yes** | 30 minutos a 2 horas | Qué tan estables son los segmentos |

**¿Qué es el bootstrap y por qué importa?**

El sistema repite el análisis 30 veces con variaciones aleatorias en los datos para ver si los mismos clientes siempre caen en el mismo grupo. Si el 90% de las veces un cliente está en el "Grupo A — Quita 50%", eso da alta confianza. Si varía mucho, significa que el segmento es frágil y las recomendaciones deben tomarse con más cautela.

| Resultado | Interpretación de negocio |
|---|---|
| ≥ 80% consistencia | Alta confianza — se puede implementar la política |
| 60–80% consistencia | Confianza media — implementar con monitoreo |
| < 60% consistencia | Exploratoria — no implementar aún, revisar datos |

> **Recomendación:** Ejecutar bootstrap la primera vez que se analiza un experimento nuevo. Omitirlo en iteraciones exploratorias y en actualizaciones diarias una vez que la política está estable.

---

## ¿Qué pasa si configuro algo mal?

El sistema tiene varios mecanismos de protección:

| Problema | Qué hace el sistema |
|---|---|
| Las tablas no existen o no son accesibles | Falla inmediatamente con un mensaje claro antes de procesar datos |
| El nombre del control no coincide con ninguna variante | Avisa y detiene la ejecución |
| Todos los clientes quedan asignados al control | Muestra una advertencia detallada explicando por qué (cuántos clientes tuvieron efecto positivo por variante) |
| Más del 90% de clientes van al control | Alerta que hay muy pocas recomendaciones de tratamiento |

---

## El flujo completo en una imagen

```
Datos del experimento (A/B test terminado)
          │
          ▼
┌─────────────────────────────┐
│  PASO 1: Preparar los datos │
│  • Unir características con │
│    resultados del experimento│
│  • Aplicar filtros elegidos  │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  PASO 2: ¿Hay señal real?   │
│  El sistema verifica que el  │
│  experimento tuvo efecto     │
│  estadísticamente real y    │
│  elige el método de análisis │
└────────────┬────────────────┘
             │
      ┌──────┴──────┐
      ▼             ▼
   Ruta A        Ruta B
  (Causal)    (Predictiva)
      │             │
      └──────┬──────┘
             │
             ▼
┌─────────────────────────────┐
│  PASO 3: Construir el árbol  │
│  • Aprende qué variables    │
│    distinguen a los clientes │
│  • Crea grupos homogéneos   │
│  • Asigna la mejor estrategia│
│    a cada grupo              │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  PASO 4: Validar resultados  │
│  • ¿Cuánto mejora la política│
│    vs. tratamiento aleatorio?│
│  • ¿Qué tan estables son    │
│    los grupos? (bootstrap)   │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  PASO 5: Aplicar a toda la  │
│  cartera activa              │
│  → Cada cliente recibe una  │
│    recomendación de estrategia│
└─────────────────────────────┘
```

---

## Preguntas frecuentes de negocio

**¿Cuándo debo correr este sistema?**
Después de que un experimento de cobranza haya terminado y tengas los resultados. El sistema necesita saber quién pagó y quién no en cada grupo de tratamiento.

**¿Necesito tener resultados "perfectos" del experimento?**
No. El sistema incluye pruebas estadísticas para detectar si las diferencias entre grupos son reales o coincidencia. Si la señal es muy débil, lo indicará en el reporte.

**¿Qué hago con el resultado?**
La salida del sistema es una tabla (`view_resultados`) con cada cliente y su estrategia recomendada. Esta tabla puede conectarse directamente a las herramientas de gestión de cobranza o al CRM.

**¿El sistema reemplaza el criterio del equipo de cobranza?**
No. El sistema es una herramienta de apoyo. El equipo siempre puede revisar las reglas del árbol, cuestionarlas y decidir si implementarlas. Las reglas son completamente transparentes.

**¿Qué tan seguido debo correrlo?**
- Una vez después de cada experimento nuevo.
- Periódicamente (mensual o trimestral) para actualizar las recomendaciones si la cartera cambia significativamente.
- No tiene sentido correrlo sin datos de un experimento nuevo.

**¿Qué significa que un cliente esté "en control"?**
Que la mejor estrategia para ese cliente, según los datos del experimento, es no aplicar ningún tratamiento especial — o que ninguna estrategia demostró ser significativamente mejor que el control para su perfil.

**¿Puedo correr el análisis solo para tarjetas de crédito y luego para préstamos por separado?**
Sí. Los filtros de producto (`product_col` y `product_val`) están diseñados exactamente para eso.

---

## Glosario de términos clave

| Término | Definición en lenguaje simple |
|---|---|
| **Tratamiento / Variante** | Una estrategia de cobranza específica (ej. quita del 20%, mensaje de recordatorio) |
| **Control** | El grupo que no recibe ninguna estrategia especial — la línea base de comparación |
| **Cura / P(cura)** | La probabilidad de que un cliente pague su deuda |
| **Segmento** | Un grupo de clientes con características similares y la misma estrategia recomendada |
| **Árbol de decisión** | Una serie de preguntas encadenadas que llevan a una recomendación |
| **Uplift** | El incremento en tasa de pago atribuible a una estrategia específica vs. el control |
| **AUC** | Métrica de precisión del modelo (entre 0.5 = aleatorio y 1.0 = perfecto) |
| **Bootstrap** | Repetir el análisis 30 veces con variaciones para medir cuán estables son los resultados |
| **SNIPS** | Estimación de cuánto mejoraría la tasa de cura si se aplicara la política a toda la cartera |
| **BH / Benjamini-Hochberg** | Método estadístico para evitar falsos positivos cuando se comparan muchos grupos al mismo tiempo |
| **Propensidad** | La probabilidad de que un cliente haya recibido un tratamiento específico (usado en correcciones estadísticas) |
| **Feature / Característica** | Una variable del cliente usada por el modelo (ej. días de atraso, monto de deuda) |
| **Widget** | Un parámetro configurable del sistema, visible como un menú o campo de texto en el notebook |
| **Notebook** | El programa interactivo donde vive todo el código de este sistema |
| **Databricks** | La plataforma en la nube donde se ejecuta el notebook |

---

*Documento creado para el equipo de Cobranza — April 2026*
*Para dudas técnicas: consultar `README_PIPELINE.md`. Para interpretar los resultados: consultar `README_OUTPUTS.md`.*
