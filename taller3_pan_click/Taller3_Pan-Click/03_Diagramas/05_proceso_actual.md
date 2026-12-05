# Diagrama 5. Proceso actual del negocio (pedidos en La Fontana)

Representación de los procesos internos de la panadería antes de Pan-Click: el pedido se solicita y se registra de forma manual y presencial.

```mermaid
flowchart TD
 A[Cliente solicita un producto o torta] --> B[Recepción de la solicitud en el establecimiento]
 B --> C[Registro manual de los detalles del pedido]
 C --> D[Verificación de disponibilidad y condiciones]
 D --> E[Preparación del producto]
 E --> F[Entrega / recogida y pago]
 F --> G[Fin del proceso]
```

## Subprocesos
| # | Subproceso | Descripción |
|---|---|---|
| 1 | Recepción | El cliente comunica el producto o encargo que necesita. |
| 2 | Registro y verificación | Se anotan los detalles y se revisan las condiciones del pedido. |
| 3 | Preparación y entrega | El negocio prepara el producto y coordina su recogida y pago. |

## Problema que Pan-Click busca resolver
El registro manual y presencial puede generar errores y pérdida de información, y los encargos de tortas y otros pedidos no cuentan con una herramienta propia (ver sección 2 del documento técnico).
