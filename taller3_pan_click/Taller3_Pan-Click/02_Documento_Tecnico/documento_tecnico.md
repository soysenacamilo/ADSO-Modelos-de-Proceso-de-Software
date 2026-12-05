# Documento técnico – Pan-Click

**Proyecto:** Sistema web de pedidos para la Panadería y Pastelería La Fontana  
**Programa:** SENA – Tecnólogo en Análisis y Desarrollo de Software  
**Equipo:** Jair Nicolas Alarcón Mora, Paula Andrea Mutis Pineda y Juan Camilo Jimenez Albor  
**Instructor:** Edwin Albeiro Ramos Villamil  
**Cliente / usuario clave:** Judith Milena Mera Felacio  
**Versión:** 2.0 – documento depurado  
**Fecha de edición:** 5 de diciembre de 2026

> Versión en Markdown del archivo `Documento_Tecnico_Pan-Click.docx` (también disponible en PDF en esta carpeta).

---

## 1. Identificación y descripción del proyecto

Pan-Click es una propuesta de sistema de información web para apoyar la gestión de productos, pedidos y tortas personalizadas de la Panadería y Pastelería La Fontana, ubicada en Centro Mayor, Bogotá D.C. El sistema contempla consulta de catálogo, carrito de compras, pedidos para recoger en el establecimiento, encargos personalizados y funciones administrativas, incluidos reportes de ventas.

Este documento describe el proyecto y la propuesta de proceso de software.

## 2. Planteamiento del problema

La presentación del proyecto plantea que los pedidos se registran de forma manual y presencial, por lo cual, al tomar los datos, podrían presentarse errores y pérdida de información al anotarlos. Además, los encargos de tortas, postres y otros pedidos no cuentan con una herramienta propia para vender, gestionar sus productos de forma organizada y analizar sus ventas.

## 3. Justificación

Pan-Click se propone como herramienta de apoyo para que los clientes consulten productos, armen pedidos y envíen solicitudes de tortas personalizadas sin tener que desplazarse previamente al local.

La solución busca ordenar la información de los pedidos y reducir errores de registro mediante formularios y datos estructurados.

Para el negocio, el panel administrativo y los reportes de ventas pueden facilitar la gestión de productos, categorías, precios y consulta de información comercial. El proyecto plantea una alternativa web propia para presentar la oferta y recibir pedidos.

## 4. Pregunta del proyecto

¿Cómo desarrollar un sistema de información web que facilite la gestión de productos y pedidos de la Panadería y Pastelería La Fontana?

## 5. Objetivos

### 5.1 Objetivo general

Desarrollar un sistema de información web denominado Pan-Click que sirva como apoyo a la gestión de productos, pedidos y tortas personalizadas de la Panadería y Pastelería La Fontana.

### 5.2 Objetivos específicos

- Desarrollar el módulo de usuarios del sistema.
- Desarrollar el módulo de productos o catálogo.
- Desarrollar el módulo de pedidos y pagos.
- Desarrollar el módulo de tortas personalizadas.
- Desarrollar el módulo de reportes gráficos e impresos.

## 6. Alcance y delimitación

### 6.1 Funcionalidades incluidas

- Acceso mediante correo y contraseña.
- Recuperación de contraseña por correo.
- Navegación, búsqueda y consulta del catálogo.
- Carrito de compra.
- Medios de pago disponibles.
- Modificación del pedido.
- Observaciones y tiempo estimado de recogida.
- Formulario para tortas personalizadas con tamaño, sabor, relleno, decoración, mensaje e imagen de referencia.
- Formulario de contacto.
- Contenido multimedia.
- Disponibilidad en varios idiomas.
- Administración de productos, categorías, precios y contenido.
- Reportes de ventas gráficos e impresos.

### 6.2 Fuera del alcance de esta versión

- Gestión de domicilios y rutas de entrega.
- Control de inventario de insumos.
- Facturación electrónica.

## 7. Proceso actual del negocio

El flujo siguiente es una representación de los procesos internos de la panadería (diagrama en [`03_Diagramas/05_proceso_actual.md`](../03_Diagramas/05_proceso_actual.md)):

Cliente solicita un producto o torta → Recepción de la solicitud en el establecimiento → Registro manual de los detalles del pedido → Verificación de disponibilidad y condiciones → Preparación del producto → Entrega / recogida y pago → Fin del proceso.

### 7.1 Subprocesos

1. **Recepción:** el cliente comunica el producto o encargo que necesita.
2. **Registro y verificación:** se anotan los detalles y se revisan las condiciones del pedido.
3. **Preparación y entrega:** el negocio prepara el producto y coordina su recogida y pago.

## 8. Recolección y análisis de información

### 8.1 Estado de las técnicas

El plan de recolección (PL01) incluye la planeación de la entrevista al propietario, formularios para clientes y trabajadores, observación del proceso interno e investigación documental.

### 8.2 Instrumentos incluidos

- Entrevista al propietario.
- Hoja de chequeo de observación.
- Encuesta a clientes.
- Lista de verificación legal y técnica.
- Matriz comparativa de sitios similares.
- Lista de entrega de información de la panadería.

## 9. Requerimientos del sistema

### 9.1 Requerimientos funcionales

| ID | Requerimiento resumido | Prioridad |
|---|---|---|
| RF1 | El sistema debe permitir el ingreso de administradores y clientes por correo electrónico y contraseña. | Alta |
| RF2 | El sistema debe permitir recuperar la contraseña por correo electrónico. | Alta |
| RF3 | El sistema debe mostrar menús de navegación. | Alta |
| RF4 | El sistema deberá tener filtro de búsqueda. | Media |
| RF5 | El sistema debe mostrar el catálogo de productos disponibles. | Alta |
| RF6 | El sistema debe generar reportes de ventas. | Alta |
| RF7 | El sistema debe mostrar contenido multimedia. | Baja |
| RF8 | El sistema deberá mostrar el carrito de compras con los pedidos. | Alta |
| RF9 | El sistema debe mostrar los medios de pago disponibles. | Alta |
| RF10 | El sistema deberá permitir modificar el pedido. | Media |
| RF11 | El sistema debe mostrar el tiempo requerido para recoger el pedido. | Baja |
| RF12 | El sistema debe permitir agregar observaciones al pedido. | Media |
| RF13 | El sistema debe incluir un formulario para encargar tortas personalizadas. | Media |
| RF14 | El sistema debe incluir un formulario de contacto. | Baja |
| RF15 | El sistema debería permitir al administrador crear, editar y eliminar productos, categorías y precios. | Media |

### 9.2 Requerimientos no funcionales

| ID | Requerimiento resumido | Categoría | Prioridad |
|---|---|---|---|
| RNF1 | Soportar al menos 100 usuarios concurrentes. | Desempeño | Media |
| RNF2 | Optimizar las imágenes de productos. | Recursos | Media |
| RNF3 | Cargar las páginas en menos de 5 segundos. | Desempeño | Media |
| RNF4 | Usar HTTPS con certificado SSL en todas las páginas. | Seguridad | Alta |
| RNF5 | Protegerse contra ataques comunes. | Seguridad | Media |
| RNF6 | Restringir el panel administrativo por roles. | Seguridad | Alta |
| RNF7 | Cumplir la Ley 1581 de 2012 y solicitar autorización para tratar datos. | Privacidad | Media |
| RNF8 | Evitar pérdida o duplicación de pedidos ante interrupciones. | Fiabilidad | Media |
| RNF9 | Dejar clara desde el inicio la oferta de productos y servicios. | Usabilidad | Media |
| RNF10 | Mantener navegación consistente y botones principales visibles. | Usabilidad | Media |
| RNF11 | Mantener diseño limpio y coherente con la identidad visual del negocio. | Usabilidad | Media |
| RNF12 | Organizar el código en módulos independientes. | Mantenibilidad | Alta |
| RNF13 | Permitir que el administrador cambie contenido, precios y promociones sin programador. | Mantenibilidad | Media |
| RNF14 | Contar con pruebas que verifiquen las funciones principales. | Testabilidad | Media |

## 10. Comparación y selección del modelo de proceso

Se analizaron Cascada, Incremental, Scrum, XP, Prototipos desechables, Espiral, RUP y prácticas DevOps/DevSecOps. La comparación y los criterios se desarrollan en los archivos de matrices del repositorio: [`01_matriz_maestra.md`](../01_Matriz/01_matriz_maestra.md), [`02_evaluacion_ponderada.md`](../01_Matriz/02_evaluacion_ponderada.md) y [`03_matriz_riesgos.md`](../01_Matriz/03_matriz_riesgos.md).

### 10.1 Evaluación ponderada propuesta

Escala: 1 = muy bajo; 5 = muy alto. La puntuación se calcula sumando (peso del criterio × calificación / 5). Los pesos suman 100.

| Modelo / enfoque | Equipo (15) | Cambios (20) | Incrementos (20) | Riesgo/calidad (15) | Cronograma (15) | Trazabilidad (15) | Puntaje |
|---|---:|---:|---:|---:|---:|---:|---:|
| Incremental | 4 | 5 | 5 | 4 | 5 | 4 | 91 |
| Scrum | 4 | 5 | 5 | 4 | 4 | 4 | 88 |
| Prototipos desechables | 4 | 5 | 4 | 3 | 5 | 4 | 84 |
| XP (prácticas) | 3 | 5 | 5 | 4 | 4 | 3 | 82 |
| DevOps/DevSecOps | 3 | 4 | 4 | 5 | 4 | 4 | 80 |
| RUP | 3 | 3 | 4 | 4 | 4 | 5 | 76 |
| Espiral | 2 | 4 | 3 | 5 | 2 | 3 | 64 |
| Cascada | 4 | 2 | 1 | 3 | 4 | 5 | 60 |

### 10.2 Decisión metodológica

Se recomienda un ciclo de vida incremental gestionado mediante Scrum.

El enfoque incremental organiza la construcción por módulos y entregas verificables; Scrum organiza la priorización, planificación, seguimiento, revisión y mejora del trabajo. Son complementarios, no modelos que deban confundirse.

Se proponen prácticas complementarias y proporcionales:

- **XP:** pruebas frecuentes, integración continua y revisión por pares.
- **Prototipos desechables:** validar visualmente catálogo, carrito, tortas y panel antes de construir la solución funcional.
- **DevOps/DevSecOps:** control de versiones, revisión de dependencias, protección de secretos y despliegues controlados. Se describe como propuesta, no como pipeline ya implementado.
- **Gestión de riesgos:** revisar privacidad, pagos, integridad de pedidos y dependencias externas.

## 11. Organización del trabajo y cronograma

### 11.1 Incrementos funcionales propuestos

| Entrega | Contenido principal | Validación |
|---|---|---|
| I0 – Análisis y diseño | Requisitos, proceso actual, casos de uso, arquitectura y prototipo no funcional | Revisión con cliente e instructor |
| I1 – Usuarios | Acceso, recuperación y roles | Pruebas de autenticación y permisos |
| I2 – Catálogo | Productos, categorías, búsqueda y contenido | Validación de catálogo, precios e imágenes |
| I3 – Pedidos | Carrito, modificación, observaciones, recogida y medios de pago definidos | Pruebas de pedido e interrupciones |
| I4 – Tortas | Formulario e imagen de referencia | Validación de campos y archivos |
| I5 – Administración y reportes | Gestión de productos/precios y reportes | Validación de operaciones y reportes |
| I6 – Calidad y entrega | Pruebas integrales, seguridad, documentación y preparación de instalación | Aprobación y autorización de publicación |

El ciclo de vida y su relación con los cinco trimestres de formación se muestran en [`03_Diagramas/01_ciclo_de_vida.md`](../03_Diagramas/01_ciclo_de_vida.md).

## 12. Calidad, pruebas y seguridad

Las pruebas deben planearse y dejar evidencia antes de afirmar que los requisitos se cumplen.

| Prueba | Qué verificar | Requisitos |
|---|---|---|
| Funcional | Acceso, catálogo, carrito, pedidos, tortas, contacto y administración | RF1–RF15 |
| Autorización | Un cliente no puede ejecutar funciones exclusivas del administrador | RNF6 |
| Seguridad | HTTPS, validación de entradas, control de archivos y protección de credenciales | RNF4, RNF5, RNF7 |
| Rendimiento | Medir concurrencia y tiempo de carga en condiciones definidas | RNF1–RNF3 |
| Fiabilidad | Reintentos e interrupciones sin perder ni duplicar pedidos | RNF8 |
| Usabilidad | Claridad de la oferta, navegación e identidad visual | RNF9–RNF11 |
| Mantenibilidad | Separación modular y capacidad de actualización administrativa | RNF12–RNF13 |
| Aceptación | Revisión de las funciones acordadas con el cliente | RF y RNF priorizados |

## 13. Riesgos principales

| Riesgo | Consecuencia | Tratamiento propuesto |
|---|---|---|
| Requisitos incompletos o ambiguos | Construir funciones que no responden al negocio | Validar requisitos y prototipos con la propietaria |
| No disponibilidad de catálogo e identidad visual | Retrasos y contenido provisional | Solicitar catálogo, precios, imágenes y marca antes de construir |
| Integración de pagos externos | Errores o transacciones no confirmadas | Elegir proveedor, usar ambiente de pruebas y validar respuestas |
| Pérdida o duplicación de pedidos | Afectación al cliente y al negocio | Diseñar transacciones, identificadores y pruebas de reintento |
| Exposición de datos personales | Riesgo legal y reputacional | Minimizar datos, restringir accesos y aplicar controles de seguridad |
| Alcance superior al tiempo disponible | Entregas incompletas | Priorizar requisitos y acordar incrementos |

La matriz completa (15 riesgos con probabilidad, impacto y contingencia) está en [`01_Matriz/03_matriz_riesgos.md`](../01_Matriz/03_matriz_riesgos.md).

## 14. Conclusiones

Pan-Click dispone de un alcance inicial, objetivos y 15 requisitos funcionales y 14 no funcionales documentados. La propuesta incremental con Scrum permite organizar el desarrollo por módulos y obtener validación progresiva. Las prácticas de XP, prototipado y DevOps/DevSecOps se consideran complementos.

## 15. Referencias documentales

- IEEE. (1998). *IEEE Std 830-1998: Recommended Practice for Software Requirements Specifications*. Referencia citada en el SRS entregado.
- Congreso de Colombia. (2012). *Ley 1581 de 2012*. Referencia citada en el SRS entregado; verificar obligaciones vigentes antes de operación.
- SENA. *PL02 – Especificación de Requisitos – IEEE 830*, plantilla citada en el SRS.
- Equipo Pan-Click. (noviembre de 2026). *Pan-Click – Especificación de requisitos de software*, versión 1.0 borrador.
- Equipo Pan-Click. (25 de noviembre de 2026). *Presentación del Proyecto Pan-Click – La Fontana*.
- Equipo Pan-Click. (noviembre de 2026). *PL01 – Recolección de Información – La Fontana*.
