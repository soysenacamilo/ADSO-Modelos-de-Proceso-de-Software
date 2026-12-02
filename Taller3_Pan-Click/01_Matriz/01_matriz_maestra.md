# 01. Matriz maestra de comparación de modelos de proceso

## Criterios del caso Pan-Click
El proyecto es un sistema web de alcance delimitado, con tres aprendices, requisitos iniciales documentados, interacción con una propietaria/administradora, cinco trimestres de formación y una primera etapa centrada en análisis y diseño. Se necesita validar requisitos de pedidos, catálogo, pagos, tortas personalizadas y reportes antes de construirlos.

| Modelo / enfoque | Características | Ajuste al caso | Ventajas para Pan-Click | Limitaciones / riesgos | Veredicto |
|---|---|---|---|---|---|
| Cascada | Fases secuenciales con aprobación por etapa. | Medio-bajo | Facilita organizar entregables documentales y fechas por trimestre. | Los cambios de requisitos del cliente pueden ser costosos; la validación funcional llega tarde. | Usar controles documentales, no como único ciclo de vida. |
| Incremental | El producto se construye y valida por módulos o entregas sucesivas. | Muy alto | Permite priorizar usuarios, catálogo, pedidos, tortas y reportes; reduce el riesgo de construir todo sin retroalimentación. | Exige definir dependencias e integración entre módulos. | Enfoque principal recomendado. |
| Scrum | Marco ágil con Product Backlog, Sprints, revisión y retrospectiva. | Alto | Da estructura al equipo de tres aprendices y permite inspeccionar avances con cliente/instructor. | Requiere disponibilidad del Product Owner y disciplina de seguimiento; los trimestres académicos no son necesariamente Sprints. | Gestión recomendada del trabajo. |
| XP | Prácticas técnicas como pruebas, integración frecuente, refactorización y programación en pareja. | Alto como complemento | Mejora calidad de formularios, cálculos de pedidos, validaciones y cambios frecuentes. | Aplicar todas las prácticas puede ser difícil con tiempos y habilidades limitados. | Adoptar prácticas seleccionadas. |
| Prototipos desechables | Maquetas rápidas que se validan y luego se descartan o reemplazan. | Alto | Ayuda a validar catálogo, carrito, formulario de tortas y panel administrativo antes de programar. | Un prototipo visual no demuestra seguridad, persistencia ni integración real. | Usar en análisis/diseño; marcarlo como no funcional. |
| Espiral | Iteraciones dirigidas por análisis de riesgos. | Medio | Útil para riesgos de pagos, datos personales y confiabilidad de pedidos. | Mayor carga de gestión de riesgos para un proyecto formativo pequeño. | Incorporar análisis de riesgos sin adoptar el modelo completo. |
| RUP | Proceso iterativo con disciplinas y fases de inicio, elaboración, construcción y transición. | Medio | Aporta trazabilidad, arquitectura y documentación; útil para ordenar entregables. | Puede resultar pesado si se aplica completo al equipo y cronograma disponible. | Tomar artefactos útiles, no implementar RUP completo. |
| DevOps / DevSecOps | Colaboración desarrollo-operación, automatización, seguridad durante el ciclo. | Medio-alto como prácticas | Git, revisión, pruebas, análisis de dependencias y despliegue controlado mejoran la entrega. | No reemplaza un modelo de ciclo de vida ni implica que exista infraestructura de producción. | Complemento técnico gradual. |

## Conclusión de la matriz
La opción más coherente es un ciclo de vida **incremental** administrado mediante **Scrum**. Los incrementos permiten separar los módulos y validarlos; Scrum ordena prioridades y retroalimentación. XP, prototipos y DevOps/DevSecOps se incorporan como prácticas complementarias y proporcionales.
