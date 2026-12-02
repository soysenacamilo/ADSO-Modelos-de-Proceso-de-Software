# Diagrama 1. Ciclo de vida incremental gestionado con Scrum

```mermaid
flowchart TD
 A[Levantamiento y validación de necesidades] --> B[Backlog de producto: RF y RNF]
 B --> C[Priorización con cliente e instructor]
 C --> D[Planificación del Sprint]
 D --> E[Análisis y diseño del módulo]
 E --> F[Construcción del incremento]
 F --> G[Pruebas unitarias e integración]
 G --> H{Criterios de aceptación cumplidos}
 H -- No --> F
 H -- Sí --> I[Revisión del incremento con cliente]
 I --> J{Aprobado}
 J -- No --> K[Registrar observaciones y actualizar backlog]
 K --> C
 J -- Sí --> L[Integración y documentación]
 L --> M[Retrospectiva y revisión de riesgos]
 M --> N{¿Quedan módulos priorizados?}
 N -- Sí --> C
 N -- No --> O[Validación final y entrega autorizada]
```

## Relación con los cinco trimestres
| Trimestre | Enfoque indicado en la presentación | Entregables / resultado esperado |
|---|---|---|
| 1 | Análisis y diseño | Plan de proyecto, levantamiento de información, diagramas de procesos, IEEE 830 o historias de usuario, prototipo no funcional y patrón de diseño. |
| 2 | Base de datos y servidor local | Diseño/implementación de base de datos y configuración de servidor local, según plan formativo. |
| 3 | Pruebas | Pruebas funcionales, integración y corrección de defectos. |
| 4 | Instalación y servidores | Preparación de instalación y entorno de servidor, con autorización y recursos disponibles. |
| 5 | Manual y servidor externo | Manuales y preparación/publicación en servidor externo si se aprueba y existe infraestructura. |

Los trimestres son hitos académicos. Los Sprints se pueden organizar dentro de cada trimestre y no tienen que durar un trimestre completo.
