# Anexo A — Contexto del Escenario

Este anexo contiene el contexto completo para la prueba práctica del Data Product Owner. Incluye la descripción de la organización, la plataforma de datos actual, el equipo disponible y las posturas de los stakeholders clave.

---

## La organización

Empresa industrial con operaciones en múltiples regiones, ~5,000 empleados y **8 unidades de negocio (BUs)** con naturalezas y objetivos distintos:

| BU | Naturaleza y objetivo |
| --- | --- |
| **BU1 — Producción Primaria** | Manufactura del producto base. Foco en eficiencia operativa, OEE y control de planta en tiempo cercano al real. Alta dependencia de sistemas MES y PLCs. Genera datos de proceso con alta frecuencia que pocas veces se gobiernan formalmente. |
| **BU2 — Transformación y Valor Agregado** | Procesa el producto primario y lo convierte en producto terminado. Intensiva en control de calidad, rendimiento de línea y scrap. Sus KPIs operativos son consumidos por otras BUs sin que siempre lo sepan. |
| **BU3 — Comercial Doméstico** | Ventas, pricing y atención a clientes nacionales. KPI central: rentabilidad por cliente y precio promedio ponderado. Declara ownership de datos que en la práctica son más usados por BU5. |
| **BU4 — Comercial Internacional** | Operaciones de venta en mercados extranjeros. Requiere datos de desempeño regional con comparabilidad histórica. Depende de dashboards que históricamente nadie ha mantenido de forma activa. |
| **BU5 — Supply Chain & Finanzas Corporativo** | Cierre financiero corporativo, consolidación de resultados e inventarios. Es el consumidor más crítico y técnicamente competente del dato de rentabilidad. Construyó reportes paralelos por falta de confianza en los datos oficiales. |
| **BU6 — Logística y Distribución** | Gestión de stock en tránsito, despacho y cumplimiento de pedidos. Toma decisiones operativas diarias basadas en KPIs de inventario que llevan años sin dueño formal ni monitoreo. |
| **BU7 — Recursos Humanos Corporativo** | Gestión de plantilla, nómina, movimientos y rotación. Administra datos personales sensibles (PII) que requieren gobierno de acceso estricto. Históricamente ha operado con cuentas de servicio compartidas y sin RLS. |
| **BU8 — Planeación Estratégica** | Forecast de demanda, planeación de capacidad y órdenes de compra. Consume datos de rentabilidad, eficiencia operativa y variables externas. Confía en modelos analíticos cuyo estado técnico real desconoce. |

---

## La plataforma de datos actual

La plataforma opera con **~180 instancias de base de datos on-premise** (distintas versiones) conectadas a una nube analítica mediante **5 mecanismos de ingesta simultáneos**:

* Jobs programados en Python (nocturnos)
* Herramienta ETL gestionada (en adopción parcial)
* Replicación por cambios incrementales (CDC)
* Bulk Copy (BCP) para cargas masivas
* Conector propietario interno (sin documentación oficial)

Cada noche se ejecutan **~320 jobs de replicación** operados por un equipo de 2–3 personas. El **incidente del mes pasado** dejó 240 tablas sin actualizar durante 4 días consecutivos. El MTTR promedio histórico oscila entre 6 y 48 horas.

**Estado actual del gobierno de datos:**

| Dimensión | Estado |
| --- | --- |
| Tests de calidad automatizados | 0 activos |
| Data contracts formalizados | 0 publicados |
| SLAs definidos y publicados | 0 |
| Cobertura del catálogo de datos | 35% de los modelos activos |
| Modelos con lineage documentado | Minoría — sin estándar |
| Permisos de acceso auditados | Sin revisión sistemática en más de 12 meses |

**Herramientas de observabilidad disponibles:**

El equipo cuenta con **Datadog** para monitoreo de pipelines e infraestructura. Actualmente tiene alertas básicas de disponibilidad configuradas para los jobs nocturnos, pero no hay métricas de calidad de datos ni SLAs instrumentados. Cualquier propuesta de medición de SLAs desde el día 1 puede apalancarse en Datadog.

---

## Equipo disponible para la Fase 0

| Rol | Disponibilidad | Restricción |
| --- | --- | --- |
| **Ingeniero de Datos Lead** | Completa para F0 y F1 | Referente técnico principal del DPO |
| **Ingeniero de Datos (observabilidad)** | Disponible hasta mediados del mes 3 | Entra a licencia médica por 4 semanas a partir del mes 3 |
| **Ingeniero de Datos (pipelines)** | No disponible hasta fin del mes 2 | Bloqueado 100% en migración ERP |
| **Data Product Owner (candidato)** | Completa | Sin equipo propio asignado aún |

---

## Posturas de los stakeholders

El candidato deberá interactuar con los siguientes perfiles durante el proceso de validación. Cada uno tiene una postura distinta frente al proceso de gobierno y modernización de datos.

| Rol | BU | Postura | Palanca efectiva para el DPO |
| --- | --- | --- | --- |
| **Gerente Comercial** | BU3 | Territorial. Declara ownership de dos assets sin ejercerlo activamente. Ante cualquier cuestionamiento responde con "es estratégico y lo presentamos al Comité Directivo". Acepta reuniones solo si recibe agenda 48h antes. Si siente pérdida de control, escala directamente con el Subdirector. | Mostrarle con datos de uso que otra BU consume más su dato que él, y que uno de sus assets tiene más de un año sin actualizarse — lo cual compromete precisamente la revisión que él mismo cita como justificación para clasificarlo como crítico. |
| **Dir. Supply Chain & Finanzas** | BU5 | Técnicamente competente y orientada a resultados. Construyó un reporte paralelo porque el dato oficial tiene alta latencia y KPIs inconsistentes. Dispuesta a cooperar si el proceso de validación produce algo concreto y visible en menos de 3 semanas. | Su pregunta incómoda para el DPO: "¿Por qué esa BU es el dueño si soy yo quien escala cuando el dato falla y quien lo usa para el cierre corporativo?" El DPO debe canalizarla como aliada, no como parte del conflicto. |
| **Líder Técnico** | BU2 | Muy seguro de sus definiciones técnicas. No cede en debates de KPIs sin evidencia empírica. No responde bien a framing de "necesito auditar tu KPI". Sí responde a problemas concretos y compartidos. | Mostrarle que el sistema de forecast de BU8 usa una versión distinta de su KPI, y que las dos versiones divergieron más de 5 puntos porcentuales durante el incidente del mes pasado. El problema se vuelve suyo también. |
| **Gerente Logística** | BU6 | Pragmático resistente al proceso. "Si el dato estuviera roto ya lo sabríamos." Cuatro años usando el mismo KPI sin incidentes reportados. No completa formularios. Acepta máximo 30 minutos de reunión. | Sin datos duros de los logs del sistema intermediario (que muestran fallas silenciosas recientes), la reunión no avanza. Con esos datos, el argumento de "ya lo sabríamos" se cae por sí solo. |
| **Gerente RH** | BU7 | Reacia a exponer su área a revisiones externas. Cuando se entera del problema de accesos no declarados, su primera reacción es defensa ("¿quién autorizó eso?"). El riesgo de que un KPI clave del Comité esté calculado incorrectamente durante dos meses la moverá a actuar. | El DPO debe llegar con el hallazgo **y** con un plan de acción concreto. Presentar solo el problema genera parálisis; presentar el problema con una ruta de solución genera colaboración. |
| **Gerente Planeación** | BU8 | Confía ciegamente en el modelo de forecast porque "siempre ha funcionado". Sin visibilidad sobre el estado técnico real del modelo. Cuando descubra que el modelo es huérfano, está marcado como borrador y depende de datos que se congelarán durante la migración ERP, pedirá solución inmediata y puede escalar con el Director General. | El DPO debe gestionar ese descubrimiento **proactivamente** — antes de que el Gerente lo descubra solo o que el modelo falle en producción. La conversación planificada con contexto es muy distinta a la reacción ante una falla en vivo. |
