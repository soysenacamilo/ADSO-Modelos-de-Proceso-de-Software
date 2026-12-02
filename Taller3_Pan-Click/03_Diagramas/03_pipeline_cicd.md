# Diagrama 3. Pipeline CI/CD y controles DevSecOps propuestos

```mermaid
flowchart TD
 A[Commit en Git] --> B[Pull request / revisión por pares]
 B --> C[Integración continua]
 C --> D[Lint y análisis estático]
 D --> E[Revisión de dependencias y secretos]
 E --> F[Pruebas unitarias]
 F --> G[Pruebas de integración]
 G --> H{¿Controles aprobados?}
 H -- No --> I[Registrar defecto y corregir]
 I --> A
 H -- Sí --> J[Construir versión candidata]
 J --> K[Desplegar en ambiente local o pruebas]
 K --> L[Pruebas de aceptación]
 L --> M{¿Cliente/instructor valida?}
 M -- No --> I
 M -- Sí --> N[Respaldo y lista de verificación]
 N --> O{¿Existe autorización y ambiente?}
 O -- No --> P[Conservar entrega en ambiente de pruebas]
 O -- Sí --> Q[Despliegue autorizado]
 Q --> R[Monitoreo y soporte]
```

## Controles sugeridos
- Repositorio Git con commits descriptivos y ramas acordadas.
- Revisión por pares antes de integrar cambios importantes.
- Pruebas de validación de formularios, permisos, pedidos y cálculos.
- No almacenar contraseñas, claves de API ni credenciales en el repositorio.
- Revisar dependencias y configuración de HTTPS antes de liberar.
- Mantener datos de prueba ficticios y separados de los datos reales del negocio.
- Despliegue productivo solo si el cliente autoriza y existe infraestructura.
