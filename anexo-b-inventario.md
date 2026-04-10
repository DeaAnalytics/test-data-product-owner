# Anexo B — Inventario de Assets

Este anexo contiene los 6 assets del inventario entregado al candidato. Cada asset presenta **información declarada** (lo que el stakeholder reporta) e **información observable** (lo que los logs, el catálogo y las auditorías muestran). El candidato recibe ambas columnas y debe analizar las brechas.

Los párrafos después de cada tabla resumen hallazgos adicionales registrados durante la auditoría inicial de cada asset. Esta información también forma parte del inventario entregado.

---

## Asset 1 — Datamart de rentabilidad por cliente

**BU principal:** BU3 (Comercial Doméstico) | **Consumidor secundario no declarado:** BU5 (Supply Chain & Finanzas)
**Tipo:** Datamart analítico · Capa Gold (declarada) · ~390 consultas/día

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Gerente Comercial BU3 | Último acceso del Gerente: hace 54 días |
| Usuarios activos (90d) | 10 (BU3) | 7 de BU3 + 19 de BU5 |
| Freshness esperada | Diaria (T+1) | T+18h post-incidente |
| KPIs documentados | 22 definidos | 8 de 22 tienen definición en catálogo |
| Tests de calidad activos | — | 0 tests automatizados |
| Fuentes upstream | Sistema ERP — módulo ventas | Sin lineage documentado |
| Última revisión de SLA | — | Sin SLA definido |

**Hallazgos de auditoría:**
Dos KPIs críticos — _margen operativo neto_ y _precio promedio ponderado_ — tienen fórmulas distintas en este datamart y en un reporte paralelo que BU5 construyó de forma independiente porque no confiaba en la latencia del dato oficial. Ambos equipos los usan para reportar al Comité Directivo y ambos creen que su versión es la oficial. No hay definición arbitrada ni documentada en el catálogo para estos dos KPIs.

---

## Asset 2 — KPI de eficiencia operativa de línea

**BU principal:** BU2 (Transformación y Valor Agregado)
**Tipo:** KPI operativo · Dos instancias activas en paralelo (herramienta BI + capa analítica)

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Líder Técnico BU2 | Sin acuerdo documentado sobre fórmula oficial |
| Usuarios activos (90d) | 11 (BU2 + BU8) | Confirmado — pero cada BU usa una versión distinta |
| Freshness esperada | Tiempo real (vía sistema MES) | Cada 3h (pipeline de réplica) |
| Fuente A | Sistema MES → herramienta BI | OEE = disponibilidad × rendimiento × calidad |
| Fuente B | BD on-prem → capa analítica | OEE = piezas buenas / (tiempo disponible × velocidad nominal) |
| SLA documentado | Ninguno | Ninguno |
| Documentación en catálogo | No existe | No existe |

**Hallazgos de auditoría:**
Durante el incidente del mes pasado, las dos versiones del KPI divergieron 5.1 puntos porcentuales durante 18 horas. BU8 (Planeación) usa la versión de la capa analítica (Fuente B) como feature del modelo de forecast (Asset 3). El Líder Técnico de BU2 cree que la versión MES es la oficial; BU8 nunca lo sabe. No hay acuerdo documentado ni escalado previo entre ambas BUs.

---

## Asset 3 — Modelo de proyección de demanda

**BU principal:** BU8 (Planeación Estratégica)
**Tipo:** Modelo analítico (ML) · Estado en catálogo: _"borrador — no usar en producción"_

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Gerente Planeación BU8 | Confirmado activo — pero no sabe el estado en catálogo |
| Dueño técnico | Analista de Datos (salió hace 5 meses) | Repositorio en cuenta personal sin acceso activo |
| Usuarios activos (90d) | 4 (BU8, cada lunes) | Confirmado — emiten órdenes de compra basadas en el output |
| Inputs del modelo | Asset 1 + Asset 2 (Fuente B) + módulo ERP compras/ventas | Módulo ERP se congela durante migración (mes 2) |
| Documentación | README desactualizado (hace 7 meses) | Feature engineering no documentado |
| Estado en catálogo | — | "borrador — no usar en producción". Gerente BU8 desconoce este estado |
| Proyecto de cómputo | Activo | En revisión de costos — cierre propuesto para el mes 6 |

**Hallazgos de auditoría:**
BU8 usa este modelo semanalmente para comprometer inventario y emitir órdenes de compra. El Gerente de BU8 no sabe que el catálogo lo marca como "borrador". Nadie conoce la lógica interna del modelo porque el código fuente está en el repositorio personal del analista que se fue hace 5 meses, sin acceso activo. El modelo depende de tablas del módulo ERP que se congelarán en el mes 2 de la migración. Si el modelo falla silenciosamente durante ese período, las órdenes de compra de la siguiente semana se emiten con proyecciones desactualizadas sin que nadie lo detecte.

---

## Asset 4 — Reporte de plantilla y movimientos de personal

**BU principal:** BU7 (Recursos Humanos Corporativo)
**Tipo:** Reporte operativo quincenal · Contiene PII sensible

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Gerente RH BU7 | Confirmado — pero desconoce los problemas del asset |
| Usuarios declarados | 2 (Gerente RH + Director RH) | 9 cuentas distintas en auditoría de 90 días |
| Cuentas sin identificar | — | 4 accesos sin persona asociada |
| Tipo de acceso | Usuarios nominales | Cuenta de servicio compartida (todos usan el mismo acceso) |
| RLS implementado | No especificado | No implementado |
| Columna _tipo\_separacion_ | Activa | Eliminada silenciosamente hace 2 meses en actualización del sistema fuente |
| Última revisión de permisos | — | Hace más de 14 meses |

**Hallazgos de auditoría:**
La cuenta de servicio compartida impide identificar individualmente quién accede al reporte. 4 de los 9 accesos registrados no tienen persona asociada. Hace 2 meses, una actualización del sistema fuente eliminó silenciosamente la columna _tipo\_separacion_. El reporte la muestra vacía desde entonces; los usuarios asumen que no hubo separaciones en ese período y no lo han reportado. Esta columna es el insumo del KPI de rotación voluntaria que el Comité Directivo revisa en su junta mensual. El Gerente RH desconoce ambas situaciones.

---

## Asset 5 — KPI de inventario en tránsito

**BU principal:** BU6 (Logística y Distribución)
**Tipo:** KPI operativo · Capa Silver (sin promoción a Gold) · Base de decisiones de despacho diario

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Sin dueño (responsable original salió hace 6 meses) | Sin registro en catálogo |
| Usuarios activos (90d) | 4 (BU6) | Confirmado — usan el dato para decisiones de despacho diario |
| Freshness esperada | Cada 4h (job de réplica bulk) | No verificable desde el inventario — requiere revisión de logs del sistema intermediario |
| SLA documentado | Ninguno | Ninguno |
| Monitoreo activo | No especificado | No verificable desde el inventario — el servidor fuente no tiene agente de monitoreo confirmado |
| Estado en catálogo | No registrado | Nunca fue catalogado |
| Capa actual | Silver | Sin criterio de promoción a Gold aplicado |

> **Nota:** La información disponible en este inventario **no es suficiente** para diagnosticar con certeza el estado operativo de este asset. Los datos de ejecución del job de réplica y el estado del servidor fuente solo son visibles en los logs del sistema intermediario, que no se incluyen aquí. Un diagnóstico responsable de este asset requiere identificar explícitamente qué información adicional es crítica, a quién solicitarla y qué riesgo existe mientras esa información no esté confirmada.

---

## Asset 6 — Dashboard de desempeño comercial regional

**BU principal:** BU4 (Comercial Internacional)
**Tipo:** Dashboard analítico · Conector directo a base de datos legacy · Datos congelados

| Campo | Declarado | Observable |
| --- | --- | --- |
| Dueño funcional | Gerente Comercial BU3 (mismo dueño que Asset 1) | Último acceso del dueño declarado: hace 54 días |
| Usuarios activos (90d) | 1 (el propio Gerente BU3) | 0 accesos en los últimos 54 días |
| Freshness esperada | Mensual | Congelado hace ~13 meses |
| Conector técnico | Conector directo a base de datos legacy | Construido por el mismo analista que construyó el Asset 3 (ya no está) |
| Criticidad declarada | P1 — "base de la revisión trimestral internacional" | Sin uso activo en los últimos 54 días |
| Documentación | Ninguna | Ninguna |
| Estado en catálogo | No registrado | No registrado |

**Hallazgos de auditoría:**
El mismo Gerente que reclama ownership de Asset 1 y Asset 6 no ha abierto ninguno de los dos en 54 días. El conector técnico al sistema legacy fue construido por el mismo analista que construyó el modelo del Asset 3 — quien ya no está en la organización. Si el conector se rompe, nadie puede repararlo. Los datos tienen 13 meses de desactualización, lo que hace al dashboard inservible para cualquier decisión actual. Sin embargo, el Gerente mantiene la clasificación P1 argumentando "lo presentamos en la revisión anual del año pasado".
