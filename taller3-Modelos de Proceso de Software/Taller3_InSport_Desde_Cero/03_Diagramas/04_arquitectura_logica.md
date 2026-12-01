# Diagrama 4. Arquitectura lógica propuesta de InSport

El diagrama representa una arquitectura lógica de referencia, no una implementación tecnológica ya construida. Los nombres de tecnologías, protocolos y servicios concretos se definirán cuando el equipo seleccione el stack y la infraestructura.

```mermaid
flowchart TB
    subgraph Usuarios
        EST[Estudiante]
        DOC[Docente]
        ADM[Administrador]
    end

    subgraph Presentacion["Capa de presentación"]
        WEB[Interfaz web adaptable]
    end

    subgraph Aplicacion["Capa de aplicación / backend"]
        AUTH[Autenticación y autorización por roles]
        REG[Gestión de usuarios y perfiles]
        INS[Gestión de disciplinas e inscripciones]
        EQ[Gestión de participantes y equipos]
        PROG[Programación de encuentros]
        RES[Registro y consulta de resultados]
        AUD[Historial y auditoría de cambios]
    end

    subgraph Datos["Capa de datos"]
        DB[(Base de datos)]
    end

    EST --> WEB
    DOC --> WEB
    ADM --> WEB
    WEB --> AUTH
    AUTH --> REG
    AUTH --> INS
    AUTH --> EQ
    AUTH --> PROG
    AUTH --> RES
    REG --> DB
    INS --> DB
    EQ --> DB
    PROG --> DB
    RES --> DB
    REG --> AUD
    INS --> AUD
    EQ --> AUD
    PROG --> AUD
    RES --> AUD
    AUD --> DB
```

## Responsabilidad de cada capa

| Componente | Responsabilidad |
|---|---|
| Interfaz web | Presentar formularios, consultas y paneles según el perfil autenticado. |
| Autenticación y autorización | Verificar identidad y validar permisos en el servidor en cada operación protegida. |
| Usuarios y perfiles | Administrar datos básicos y roles de estudiante, docente y administrador. |
| Disciplinas e inscripciones | Consultar disciplinas y registrar inscripciones evitando duplicados según las reglas aprobadas. |
| Participantes y equipos | Organizar participantes de acuerdo con las reglas definidas por la institución. |
| Programación | Crear y consultar encuentros, validando conflictos de horario y asignación. |
| Resultados | Registrar y consultar resultados por perfiles autorizados. |
| Auditoría | Mantener evidencia de operaciones relevantes: actor, fecha, acción y referencia al registro afectado. |
| Base de datos | Persistir usuarios, disciplinas, inscripciones, equipos, encuentros, resultados y eventos de auditoría. |

## Reglas y límites de diseño

- La autorización debe verificarse en backend; ocultar botones en la interfaz no es suficiente.
- Las contraseñas deben almacenarse mediante un mecanismo de hash seguro, nunca en texto plano.
- Los datos personales se limitarán a los estrictamente necesarios y solo serán visibles para roles autorizados.
- Las reglas de unicidad y consistencia deben reforzarse en la base de datos, además de validarse en la interfaz y el backend.
- El diagrama no define una tecnología específica ni implica que la aplicación ya esté desplegada.
