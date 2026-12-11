# Software Quality Assurance

Portafolio académico de Calidad de Software (2024, Ingeniería en Informática, Duoc UC). Reúne dos casos de estudio orientados al diseño de pruebas, evaluación de requisitos, registro de resultados y gestión de defectos.

## E-commerce — Evaluación de calidad

Trabajo grupal enfocado en la validación de los flujos críticos de una plataforma de comercio electrónico en ambientes de desarrollo y QA, según los registros originales.

### Estrategia de testing

- Diseño de casos de prueba con identificadores, resultados esperados y obtenidos, criterios de aceptación, técnica y estimación de tiempo.
- Pruebas funcionales de autenticación, registro, recuperación de contraseña, carrito, pagos, filtros, historial y notificaciones.
- Pruebas no funcionales de rendimiento, seguridad y usabilidad.
- Técnicas de caja negra, caja blanca e híbrida, según la clasificación de la planilla.
- Registro de defectos con descripción, impacto, pasos de reproducción, prioridad, estado y asignación.

### Resultados registrados

| Indicador | Resultado |
|---|---:|
| Casos de prueba | 13 |
| Funcionales / no funcionales | 9 / 4 |
| Exitosos | 4 (30,77 %) |
| Fallidos | 9 (69,23 %) |
| Defectos abiertos | 9 |
| Prioridad alta / media | 6 / 3 |
| Cobertura de funcionalidades críticas declarada en el informe | 80 % |

La cobertura del 80 % corresponde a lo reportado en el informe académico; no es una medición de cobertura de código ni se dispone del universo completo de requisitos para recalcularla.

### Hallazgos principales

| ID de caso | Hallazgo registrado | Prioridad en el listado |
|---|---|---|
| 1 | Autenticación acepta credenciales incorrectas | Alta |
| 2 | No llega el enlace de recuperación | Alta |
| 3 | Los productos no se agregan al carrito | Alta |
| 4 | La selección del método de pago congela la pantalla | Alta |
| 5 | El filtro de precio devuelve productos fuera de rango | Media |
| 7 | El registro admite correos duplicados | Alta |
| 9 | El carrito carga en 7 segundos; el criterio exige menos de 5 | Media |
| 11 | Algunas páginas sensibles carecen de HTTPS | Alta |
| 13 | No llega la confirmación del pedido | Media |

Los casos 6, 8, 10 y 12 figuran como exitosos: historial de pedidos, eliminación de productos, almacenamiento protegido de contraseñas (según el registro) y visibilidad del botón de confirmación, respectivamente. Los nueve defectos se registraron como abiertos en el ciclo 1. El informe propone correcciones y futuras pruebas de regresión; no demuestra que se hayan cerrado esos defectos.

### Entregables

| Archivo | Contenido |
|---|---|
| [Test_Cases.xlsx](ecommerce-testing/test-planning/Test_Cases.xlsx) | Casos de prueba, resultados y criterios de aceptación. |
| [Defect_Report.docx](ecommerce-testing/defect-management/Defect_Report.docx) | Descripción y pasos de reproducción de los nueve defectos. |
| [Defect_Log.xlsx](ecommerce-testing/defect-management/Defect_Log.xlsx) | Registro de prioridades, estados, asignaciones y ciclo de pruebas. |
| [Test_Evidence.docx](ecommerce-testing/test-evidence/Test_Evidence.docx) | Evidencia documental de los 13 casos. |
| [Software_Test_Report.pdf](ecommerce-testing/documentation/Software_Test_Report.pdf) | Informe consolidado, alcance, métricas y recomendaciones. |

## Restaurante Siglo XXI — Plan de pruebas

Caso de planificación para una aplicación web y móvil de gestión de pedidos, mesas, inventario, pagos y usuarios del restaurante. El documento define una estrategia de verificación para la versión 1.0 del sistema descrito.

- Ambiente de prueba propuesto para web y móvil, con Node.js, MongoDB y React Native como parte del contexto técnico descrito.
- Niveles de pruebas: unidad, integración, sistema y aceptación.
- Tipos de pruebas: funcionales, seguridad, rendimiento y regresión.
- Calendarización propuesta de siete semanas: instalación (1), unidad (2), integración (2), aceptación (1) y análisis (1).
- Trazabilidad planteada respecto a los requisitos funcionales y no funcionales; criterio de rendimiento propuesto de menos de 30 segundos para el 95 % de las transacciones.

**Entregable:** [Restaurant_Test_Plan.docx](restaurant-testing/Restaurant_Test_Plan.docx).

Se conserva como ejercicio de diseño y planificación. No se incluye una aplicación del restaurante ni resultados que acrediten la ejecución de este plan.

## Estructura del repositorio

```text
software-quality-assurance/
├── ecommerce-testing/
│   ├── test-planning/
│   │   └── Test_Cases.xlsx
│   ├── defect-management/
│   │   ├── Defect_Report.docx
│   │   └── Defect_Log.xlsx
│   ├── test-evidence/
│   │   └── Test_Evidence.docx
│   └── documentation/
│       └── Software_Test_Report.pdf
├── restaurant-testing/
│   └── Restaurant_Test_Plan.docx
└── README.md
```

## Herramientas y competencias

- Excel: diseño de casos, criterios de aceptación y seguimiento de defectos.
- Word y PDF: documentación técnica, evidencias e informes de cierre.
- QA: análisis de requisitos, testing funcional y no funcional, gestión de defectos, trazabilidad y comunicación de hallazgos.

## Alcance y notas de consistencia

Los entregables son documentos académicos originales, con nombres de archivo simplificados y el informe consolidado exportado a PDF. No se incluyen el código fuente de los sistemas evaluados, scripts automatizados, registros de ejecución independientes ni capturas de pantalla de los defectos. Los resultados corresponden a los registros de 2024, no a una nueva ejecución de pruebas.

Para las métricas de ejecución se utiliza la planilla de casos junto al reporte de evidencia; para prioridades, el listado de defectos. El informe menciona la eliminación de productos como un defecto, pero el caso 8 figura exitoso en ambos registros de ejecución. También existen diferencias entre documentos en niveles de impacto (por ejemplo, casos 3, 4, 5 y 13), nombres de testers y clasificación de algunas técnicas. Se conservan los originales sin corregir retroactivamente sus contenidos. Las prioridades del listado no deben confundirse con los niveles de impacto del reporte de evidencia.

No se acredita una auditoría de seguridad completa, una certificación de calidad ni una implementación productiva. Las tecnologías del caso restaurante son parte del ambiente planteado y no prueban desarrollo o automatización efectiva.
