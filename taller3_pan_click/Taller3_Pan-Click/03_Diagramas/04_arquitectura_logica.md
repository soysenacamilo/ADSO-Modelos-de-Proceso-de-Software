# Diagrama 4. Arquitectura lógica propuesta de Pan-Click

La presentación define una arquitectura web modular de tres capas: cliente, API y base de datos relacional. El backend y la tecnología concreta siguen por definir. El diagrama es lógico y no representa una implementación terminada.

```mermaid
flowchart TB
 C[Cliente: PC / tablet / móvil] --> WEB[Interfaz web adaptable]
 A[Administrador] --> WEB
 WEB --> API[API / lógica de negocio]
 API --> AUTH[Autenticación y roles]
 API --> CAT[Catálogo y categorías]
 API --> PED[Carrito y gestión de pedidos]
 API --> TORT[Tortas personalizadas]
 API --> REP[Reportes de ventas]
 API --> CONT[Contacto y contenido]
 AUTH --> DB[(Base de datos relacional)]
 CAT --> DB
 PED --> DB
 TORT --> DB
 REP --> DB
 CONT --> DB
 API <--> MAIL[Servicio externo de correo]
 API <--> PAY[Proveedor externo de pago]
 WEB <-->|HTTPS| API
```

## Responsabilidad de los componentes
| Componente | Responsabilidad |
|---|---|
| Interfaz web | Mostrar inicio, acceso, catálogo, carrito, formulario de tortas, contacto y panel administrativo. |
| API / lógica de negocio | Validar reglas, coordinar operaciones y exponer servicios a la interfaz. |
| Autenticación y roles | Gestionar acceso de clientes y administradores; restringir operaciones administrativas. |
| Catálogo | Consultar productos, categorías, precios e imágenes; permitir administración autorizada. |
| Pedidos | Gestionar carrito, medios de pago disponibles, observaciones, modificaciones y recogida. |
| Tortas personalizadas | Registrar tamaño, sabor, relleno, decoración, mensaje e imagen de referencia. |
| Reportes | Generar reportes de ventas gráficos e impresos para el administrador. |
| Base de datos | Persistir usuarios, productos, categorías, pedidos y solicitudes de tortas. |
| Correo | Recuperación de contraseña y notificaciones, sujeto a proveedor por seleccionar. |
| Pago | Integración segura con el proveedor que se seleccione; no almacenar datos sensibles de tarjeta en Pan-Click salvo diseño y cumplimiento expresamente aprobado. |

## Reglas de arquitectura y seguridad
- La comunicación entre navegador y servidor debe usar HTTPS (RNF4).
- Los permisos administrativos se validan en servidor (RNF6).
- Las contraseñas no deben almacenarse en texto plano.
- La operación de compra debe tolerar interrupciones sin perder ni duplicar pedidos (RNF8).
- Las imágenes deben optimizarse (RNF2) y las páginas deben cumplir el objetivo de carga menor a cinco segundos (RNF3).
- El diseño modular debe facilitar mantenimiento (RNF12).
- La base de datos será relacional según la presentación; el motor específico está pendiente.
- El sistema debe considerar la Ley 1581 de 2012 y las autorizaciones/políticas aplicables (RNF7); validar con el negocio y el instructor los detalles legales antes de operar con datos reales.
