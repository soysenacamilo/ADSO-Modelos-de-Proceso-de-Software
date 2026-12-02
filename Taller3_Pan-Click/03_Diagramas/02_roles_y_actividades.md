# Diagrama 2. Roles y actividades del equipo

```mermaid
flowchart LR
 PO[Product Owner: representante del negocio] -->|Aclara necesidades y prioriza| PB[Product Backlog]
 SM[Scrum Master / facilitador] -->|Facilita eventos y elimina impedimentos| SP[Sprint]
 DEV[Equipo de desarrollo: 3 aprendices] -->|Analiza, diseña, programa y prueba| INC[Incremento]
 CLIENTE[Judith Milena Mera Felacio] -->|Valida procesos y entregables| REV[Revisión]
 INST[Edwin Albeiro Ramos Villamil] -->|Orienta y evalúa| REV
 REV -->|Retroalimentación| PB
 QA[Calidad y pruebas] -. transversal .-> SP
 SEC[Seguridad y privacidad] -. transversal .-> INC
 SCM[Git y control de versiones] -. transversal .-> SP
```

## Asignación propuesta (por confirmar)
| Persona / rol | Responsabilidad propuesta | Observación |
|---|---|---|
| Jair Nicolas Alarcón Mora | Análisis funcional y documentación de requisitos. | La asignación es propuesta; el SRS no define roles individuales. |
| Juan Camilo Jimenez Albor | Diseño de interfaz y apoyo a arquitectura/implementación. | La asignación es propuesta. |
| Paula Andrea Mutis Pineda | Diseño de datos, pruebas y documentación de calidad. | La asignación es propuesta. |
| Judith Milena Mera Felacio | Product Owner / cliente clave: prioriza necesidades del negocio y valida entregables. | Confirmar disponibilidad y autoridad de aceptación. |
| Edwin Albeiro Ramos Villamil | Instructor y revisor del proceso formativo. | Orienta y revisa; no reemplaza la aceptación del cliente. |

En Scrum, los tres aprendices colaboran como Developers. La distribución anterior organiza tareas, pero no crea subequipos rígidos. El equipo debe acordar quién facilita Scrum y cómo se toman decisiones.
