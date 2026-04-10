> **Instrucción:** Haz un fork de este repositorio, sube tu documento de trabajo y material de apoyo al fork, y envía el link al Gerente Data Platform antes de la sesión de revisión.

# Prueba Práctica — Data Product Owner

**Área:** Digital y Datos — Data Factory

---

## Propósito

Esta prueba evalúa la capacidad del candidato para **diseñar y operar el proceso de validación y gobierno de assets de datos** como primer paso de una modernización de plataforma bajo el principio de no lift-and-shift.

No se evalúa conocimiento de herramientas. Se evalúa **juicio de producto**: cómo el candidato conecta con equipos multidisciplinarios, resuelve ambigüedades, define criterios propios para el nuevo modelo de trabajo, y construye un roadmap ejecutable con las restricciones reales del equipo.

---

## Instrucciones de entrega

| Campo | Valor |
| --- | --- |
| **Formato del entregable** | Un documento de trabajo (Word, Notion, Confluence, PDF — a elección del candidato) más un material de apoyo para la sesión de revisión presencial (slides, Miro, Figma o equivalente — máximo 15 láminas). |
| **Envío** | Haz un fork de este repositorio, sube ambos entregables al fork y envía el link al Gerente Data Platform antes de la sesión. |

> No hay formato impuesto para el documento de trabajo. El candidato elige cómo organizar y presentar su análisis. El criterio es que sea defendible, coherente y ejecutable.

---

## El problema a resolver

La organización enfrenta una modernización de su plataforma de datos con una restricción central:

> **No se hará lift-and-shift de los productos de datos actuales.** Antes de migrar o reconstruir cualquier asset, debe completarse una Fase 0 de validación y gobierno.

El candidato entra como Data Product Owner en esa Fase 0. El estado actual de la plataforma refleja deuda estructural acumulada:

* 0 SLAs definidos y publicados
* 0 data contracts formalizados
* 0 tests de calidad automatizados
* Catálogo con cobertura del 35% de los modelos activos
* Dueños funcionales que no ejercen ownership activo
* KPIs con doble definición y sin fuente de verdad arbitrada
* Assets en producción sin documentación técnica ni dueño técnico activo
* Permisos de acceso sin revisión sistemática en más de 12 meses

El candidato trabaja con los materiales de referencia:

* [**Anexo A: Contexto del Escenario**](anexo-a-contexto.md) — Organización (8 BUs), plataforma actual y posturas de stakeholders
* [**Anexo B: Inventario de Assets**](anexo-b-inventario.md) — 6 assets con información declarada vs. observable

---

## Instrucción sobre información incompleta

El inventario en el Anexo B combina dos tipos de situaciones distintas:

1. **Assets con contradicción identificable desde el inventario** — la información disponible es suficiente para detectar la brecha, el riesgo o la inconsistencia. El candidato debe identificarla y proponer cómo resolverla.
2. **Assets donde la información disponible es insuficiente para diagnosticar con certeza** — el candidato no encontrará la contradicción en los datos entregados porque requeriría acceso a fuentes adicionales (logs, auditorías, entrevistas directas). En estos casos, la respuesta esperada **no es asumir que todo está bien** — es identificar explícitamente qué información adicional es crítica, a quién se la pediría y qué riesgo existe hasta tenerla confirmada.

> **Regla general:** cuando la información disponible sea insuficiente para clasificar un asset con confianza, señaliza el riesgo como activo y describe qué necesitas confirmar antes de cerrar el diagnóstico. No asumas que la información que falta es favorable.

---

## Entregable esperado

El candidato prepara el documento de trabajo y el material de apoyo abordando los siguientes puntos, aplicados al inventario de 6 assets:

### 1. Análisis del inventario

Para cada asset: brecha entre lo declarado y lo observable, riesgo o contradicción principal identificada, información adicional requerida antes de clasificarlo y a quién se la pedirías, y decisión de acción recomendada.

### 2. Modelo de ownership

Criterios para asignar responsabilidades sobre los assets; proceso para los casos sin dueño declarado, con dueño que no ejerce, y cuando dos equipos disputan la definición de un KPI o la propiedad de un dato.

### 3. Criterios de priorización y criticidad

Framework propio para clasificar los assets según su impacto en el negocio, riesgo operativo y esfuerzo de validación. Este framework es el instrumento con el que el candidato toma todas las decisiones de secuencia — debe ser lo suficientemente explícito para que un tercero pueda aplicarlo al mismo inventario y llegar a un orden similar.

### 4. Proceso de limpieza y definición de KPIs

Cómo se arbitran definiciones en conflicto, quién aprueba la versión oficial y cómo se asegura que ese acuerdo sea durable.

### 5. Framework de SLAs

Propuesta para comprometer niveles de servicio entre la plataforma y los equipos consumidores, incluyendo cómo se miden y qué pasa cuando no se cumplen.

### 6. Nuevo modelo de trabajo para productos de datos (Way of Working)

El candidato define qué atributos debe tener un asset para considerarse "gobernado y listo para modernizarse". Este es un entregable abierto: puede proponer los atributos que considere necesarios y debe sustentar por qué cada uno es relevante y qué problema resuelve. No se espera una respuesta predeterminada — se evalúa la coherencia, completitud y defensibilidad de la propuesta.

### 7. Roadmap ilustrativo de un asset

El candidato selecciona **un asset del inventario** y construye su roadmap de gobernanza y modernización como caso ilustrativo. El objetivo no es cubrir todos los assets ni anclar el plan a fechas: es demostrar **cómo se transforma el análisis y diseño de los entregables anteriores en un plan de trabajo ejecutable** para un asset concreto. No se evalúa gestión de equipo — se evalúa la metodología para llevar un asset desde su estado actual hasta "gobernado y listo para modernizarse". El entregable incluye:

* **Criterio de priorización** — el candidato declara el criterio con el que ordenaría todos los assets para saber por cuál empezar. Este criterio debe ser aplicable a cualquier asset del inventario, no solo al elegido. Por limitaciones de tiempo del ejercicio, la selección del asset a desarrollar puede ser libre — lo que se evalúa es que el criterio sea coherente, explícito y aplicable.
* **Fases del asset** — qué etapas conceptuales debe atravesar el asset desde su estado actual hasta estar "gobernado y listo para modernizarse" según el Way of Working del Entregable 6. Las fases son definidas por el candidato — no hay una secuencia predefinida correcta.
* **Criterios de entrada y salida por fase** — qué condiciones deben cumplirse para entrar a cada fase y para darla por completada. Estos criterios deben ser verificables, no declarativos.
* **Dependencias que condicionan la secuencia** — qué debe resolverse antes de que este asset pueda avanzar, ya sea en otros assets, en stakeholders o en la plataforma. El candidato nombra esas dependencias y explica cómo impactan la secuencia.
* **Qué queda fuera del scope de este roadmap** — qué trabajo relacionado con el asset el candidato decide no abordar en esta propuesta, y por qué.

---

## Sesión de revisión

La sesión de revisión será la presentación del análisis y el sustento de las decisiones. El candidato debe estar preparado para:

* Defender su enfoque y las decisiones tomadas con argumentos basados en evidencia.
* Ajustar su propuesta ante restricciones o escenarios nuevos introducidos durante la sesión.
* Expandir con ejemplos concretos de experiencia profesional los problemas que identifica en el inventario.

---

## Materiales de referencia

| Documento | Enlace |
| --- | --- |
| Anexo A — Contexto del Escenario | [Ver documento](anexo-a-contexto.md) |
| Anexo B — Inventario de Assets | [Ver documento](anexo-b-inventario.md) |
