# 03. Matriz de riesgos del proyecto Pan-Click

Escala: Probabilidad (P) e Impacto (I) de 1 a 5. Nivel = P × I.  
1–4 Bajo; 5–9 Medio; 10–15 Alto; 16–25 Crítico. La valoración es inicial y debe revisarse con el equipo y el cliente.

| ID | Riesgo | Categoría | P | I | Nivel | Prevención / mitigación | Contingencia | Responsable sugerido |
|---|---|---|---:|---:|---:|---|---|---|
| R01 | Requisitos ambiguos o incompletos sobre el flujo de pedido y modificación. | Requisitos | 4 | 4 | 16 Crítico | Validar casos de uso, reglas y criterios con la propietaria; prototipos y revisión del SRS. | Registrar decisión, ajustar backlog y replanificar el incremento. | Analista / Product Owner |
| R02 | El cliente no entrega a tiempo catálogo, precios, fotos y marca. | Dependencia | 4 | 4 | 16 Crítico | Lista de entrega PL01, fechas acordadas y seguimiento. | Usar datos ficticios solo para prototipo, marcados como demostración; no publicar información inventada. | Product Owner |
| R03 | Alcance excesivo frente a equipo de tres aprendices y tiempo disponible. | Gestión | 4 | 4 | 16 Crítico | Priorizar MVP, dividir módulos y controlar cambios. | Posponer idiomas, multimedia u otras funciones de menor prioridad si el cliente/instructor lo aprueba. | Scrum Master / equipo |
| R04 | Integración con proveedor de pago no definido o no disponible. | Externo / técnico | 3 | 5 | 15 Alto | Investigar API, costos, ambiente de pruebas y requisitos antes de comprometer integración. | Dejar flujo simulado claramente identificado en prototipo hasta aprobación del proveedor. | Líder técnico |
| R05 | Exposición de datos personales o tratamiento sin autorización y avisos adecuados. | Legal / seguridad | 3 | 5 | 15 Alto | Minimizar datos, definir finalidad, autorización, política y permisos; validar obligaciones aplicables. | Suspender recolección/uso de datos reales hasta corregir controles y obtener autorizaciones. | Responsable de seguridad / cliente |
| R06 | Acceso no autorizado al panel administrativo. | Seguridad | 3 | 5 | 15 Alto | Autenticación, autorización por roles en servidor, contraseñas protegidas y pruebas negativas. | Deshabilitar cuentas afectadas, restablecer credenciales y revisar registros. | Backend / QA |
| R07 | Pedidos duplicados o perdidos por interrupción de conexión. | Fiabilidad | 3 | 5 | 15 Alto | Identificador de operación, transacciones, validación de estado y pruebas de reintento. | Conciliar pedido con administrador y registrar incidente; no duplicar cobros. | Backend / QA |
| R08 | Imágenes pesadas afectan el tiempo de carga menor a 5 segundos. | Rendimiento | 3 | 3 | 9 Medio | Optimizar formato, dimensiones, compresión y carga diferida. | Sustituir imágenes pesadas y ajustar recursos. | Frontend |
| R09 | La solución no soporta la concurrencia objetivo de 100 usuarios. | Rendimiento | 2 | 4 | 8 Medio | Pruebas de carga con entorno y datos representativos; optimizar consultas. | Ajustar hosting/arquitectura y revisar el requisito con el cliente. | Líder técnico |
| R10 | Recuperación de contraseña o notificaciones fallan por servicio de correo. | Dependencia | 3 | 3 | 9 Medio | Seleccionar proveedor, probar SMTP/API y manejar errores. | Procedimiento manual temporal de recuperación con verificación de identidad. | Backend |
| R11 | Cambios de precios o productos generan inconsistencias en pedidos históricos. | Datos / negocio | 3 | 4 | 12 Alto | Guardar detalle y precio aplicado al momento de confirmar pedido; control de cambios. | Corrección autorizada y trazabilidad de ajuste. | Backend / cliente |
| R12 | Retrasos por falta de disponibilidad del cliente o instructor para validar. | Gestión | 3 | 3 | 9 Medio | Programar revisiones cortas y enviar prototipos/documentos con anticipación. | Reordenar tareas que no dependan de aprobación; dejar decisiones pendientes documentadas. | Scrum Master |
| R13 | Vulnerabilidades por dependencias o configuraciones inseguras. | Seguridad técnica | 3 | 4 | 12 Alto | Mantener dependencias, revisar configuración, análisis estático y revisión de código. | Actualizar/revertir dependencia y corregir antes de liberar. | Equipo técnico |
| R14 | Respaldo insuficiente o no probado. | Operación | 2 | 5 | 10 Alto | Definir política de respaldo y probar restauración en ambiente seguro. | Restaurar último respaldo verificado y documentar pérdida residual. | Administrador técnico |
| R15 | Prototipo se interpreta como sistema funcional. | Alcance / comunicación | 3 | 3 | 9 Medio | Rotular prototipo como no funcional y separar datos de demostración. | Aclarar alcance y actualizar acta/entregable. | Analista |

## Seguimiento
Revisar la matriz al inicio y cierre de cada Sprint y cuando cambien requisitos, proveedor de pago, tratamiento de datos o arquitectura. Los riesgos críticos R01–R03 requieren seguimiento prioritario. Los riesgos de seguridad, pagos y privacidad deben verificarse mediante pruebas y revisión técnica, no solo inspección visual.
