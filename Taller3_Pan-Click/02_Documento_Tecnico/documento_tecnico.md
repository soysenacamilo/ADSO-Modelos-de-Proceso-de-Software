# DOCUMENTO TÉCNICO DE ARQUITECTURA DE PROCESOS Y CICLO DE VIDA DEL SOFTWARE

**PROYECTO:** Pan-Click – Sistema web de pedidos para Panadería y Pastelería La Fontana  
**PROGRAMA:** Formación SENA en desarrollo de software  
**EQUIPO:** Jair Nicolas Alarcón Mora, Juan Camilo Jimenez Albor y Paula Andrea Mutis Pineda  
**INSTRUCTOR:** Edwin Albeiro Ramos Villamil  
**CLIENTE / USUARIO CLAVE:** Judith Milena Mera Felacio  
**FECHA:** 1 de diciembre de 2026  
**VERSIÓN:** 1.0.0  

---

# 1. RESUMEN EJECUTIVO Y CONTEXTO DEL PROYECTO

## 1.1 Descripción del problema y dominio
Pan-Click se plantea para la Panadería y Pastelería La Fontana, ubicada en Centro Mayor, Bogotá D.C. Según la presentación del proyecto, el negocio fabrica y vende panes, postres y pasteles. Los procesos que se busca apoyar son la toma y gestión de pedidos, los encargos de tortas personalizadas y la consulta de reportes de ventas.

La presentación describe que los pedidos se registran manual y presencialmente, por lo que el cliente debe desplazarse al establecimiento y pueden presentarse errores al anotar la solicitud. También señala que los encargos de tortas personalizadas no cuentan con un medio estructurado y que el negocio requiere una herramienta propia para vender, promocionar productos y analizar ventas. La misma presentación indica que estos hallazgos deben confirmarse con los resultados de entrevista y encuesta; por tanto, se tratan aquí como diagnóstico preliminar, no como mediciones concluyentes.

## 1.2 Objetivo general
Desarrollar un sistema de información web denominado Pan-Click que sirva como apoyo a la gestión de productos, pedidos y tortas personalizadas de la Panadería La Fontana.

## 1.3 Objetivos específicos
- Desarrollar el módulo de usuarios del sistema.
- Desarrollar el módulo de productos o catálogo.
- Desarrollar el módulo de pedidos y pagos.
- Desarrollar el módulo de tortas personalizadas.
- Desarrollar el módulo de reportes gráficos e impresos.

## 1.4 Alcance funcional
**Incluido en el alcance descrito por el SRS y la presentación:**
- Inicio de sesión con correo y contraseña y recuperación de contraseña.
- Gestión de usuarios y roles.
- Menús de navegación, búsqueda y catálogo de productos.
- Carrito, medios de pago, modificación de pedidos, observaciones y tiempo estimado para recoger.
- Formulario de tortas personalizadas con tamaño, sabor, relleno, decoración, mensaje e imagen de referencia.
- Formulario de contacto, contenido multimedia y disponibilidad en varios idiomas.
- Panel de administración para productos, categorías, precios, contenido y reportes de ventas gráficos e impresos.

**Fuera del alcance de esta versión:**
- Gestión de domicilios y rutas de entrega.
- Control de inventario de insumos.
- Facturación electrónica.
- Aplicación móvil nativa.

Estas exclusiones proceden del SRS y la presentación. Podrían evaluarse en versiones futuras, pero no se consideran compromisos de la primera versión.

## 1.5 Contexto y usuarios
| Usuario | Necesidad / actividad |
|---|---|
| Cliente (visitante o registrado) | Consultar catálogo, buscar, agregar al carrito, realizar pedidos, modificar información permitida, agregar observaciones, encargar tortas y contactar al negocio. |
| Administrador | Gestionar productos, categorías, precios, contenido y promociones; consultar pedidos y generar reportes. |
| Propietaria / cliente clave | Suministrar información real del negocio, validar requisitos y aprobar entregables. |
| Equipo de desarrollo | Analizar, diseñar, construir, probar y documentar el sistema. |
| Instructor / revisor | Orientar el proceso formativo y revisar los entregables. |

# 2. REQUISITOS Y RESTRICCIONES TÉCNICAS

## 2.1 Requisitos funcionales del SRS
El SRS IEEE 830 entregado identifica 17 requisitos funcionales. Se conserva su numeración original.

| ID | Requisito resumido | Prioridad SRS |
|---|---|---|
| RF1 | Ingresar con correo electrónico y contraseña. | Alta |
| RF2 | Recuperar contraseña por correo electrónico. | Alta |
| RF3 | Mostrar menús de navegación. | Alta |
| RF4 | Disponer de filtro de búsqueda. | Media |
| RF5 | Mostrar catálogo de productos disponibles. | Alta |
| RF6 | Generar reportes de ventas. | Alta |
| RF7 | Disponibilidad en varios idiomas. | Baja |
| RF8 | Mostrar contenido multimedia. | Baja |
| RF9 | Mostrar carrito de compras con pedidos. | Alta |
| RF10 | Mostrar medios de pago disponibles. | Alta |
| RF11 | Permitir modificar el pedido. | Media |
| RF12 | Mostrar tiempo requerido para recoger el pedido. | Baja |
| RF13 | Permitir agregar observaciones al pedido. | Media |
| RF14 | Incluir formulario para encargar tortas personalizadas. | Media |
| RF15 | Permitir adjuntar imagen de referencia. | Media |
| RF16 | Incluir formulario de contacto. | Baja |
| RF17 | Permitir al administrador crear, editar y eliminar productos, categorías y precios. | Media |

## 2.2 Requisitos no funcionales del SRS
| ID | Requisito resumido | Tipo / prioridad |
|---|---|---|
| RNF1 | Soportar al menos 100 usuarios concurrentes. | Desempeño / Media |
| RNF2 | Optimizar imágenes de productos. | Recursos / Media |
| RNF3 | Cargar páginas en menos de 5 segundos. | Desempeño / Media |
| RNF4 | Usar HTTPS con certificado SSL en todas las páginas. | Seguridad / Alta |
| RNF5 | Protegerse contra ataques comunes. | Seguridad / Media |
| RNF6 | Restringir el panel administrativo por roles. | Seguridad / Alta |
| RNF7 | Cumplir Ley 1581 de 2012 y solicitar autorización para tratamiento de datos. | Seguridad / Media |
| RNF8 | Evitar pérdida o duplicación de pedidos ante interrupción de conexión. | Fiabilidad / Media |
| RNF9 | Dejar clara desde el inicio la oferta de productos y servicios. | Usabilidad / Media |
| RNF10 | Mantener navegación consistente y botones principales visibles. | Usabilidad / Media |
| RNF11 | Diseño limpio y coherente con identidad visual de La Fontana. | Usabilidad / Media |
| RNF12 | Código organizado en módulos independientes. | Mantenibilidad / Alta |
| RNF13 | Permitir que administrador cambie contenido, precios y promociones sin programador. | Mantenibilidad / Media |
| RNF14 | Contar con pruebas que verifiquen las funciones principales. | Testabilidad / Media |

## 2.3 Restricciones, supuestos y dependencias
- Los usuarios necesitan conexión a internet y navegador actualizado.
- La panadería debe suministrar catálogo, precios, imágenes, logo y colores.
- Se requiere hosting compatible con HTTPS y con el objetivo de concurrencia.
- La recuperación de contraseñas depende de un servicio de correo.
- Los medios de pago dependen del proveedor elegido y sus condiciones.
- Los pedidos de esta versión se recogen en el establecimiento.
- El backend, motor de base de datos, hosting, proveedor de pago y proveedor de correo están por definir.
- La presentación indica una arquitectura web modular de tres capas y base de datos relacional.
- La interfaz prevista usa HTML, CSS y JavaScript sobre HTTPS.

## 2.4 Requisitos de calidad y aceptación técnica
Los objetivos numéricos del SRS deben convertirse en pruebas verificables. Por ejemplo, RNF1 se comprobará con una prueba de carga que simule 100 usuarios concurrentes en un entorno definido; RNF3 se medirá con páginas y condiciones de red acordadas; RNF4 se revisará verificando HTTPS; RNF6 mediante pruebas de acceso permitido y denegado; RNF8 mediante pruebas de reintento e interrupción; RNF14 mediante evidencias de pruebas.

# 3. ANÁLISIS DE PROCESOS Y RECOLECCIÓN DE INFORMACIÓN

## 3.1 Fuentes revisadas
Se analizaron tres archivos del proyecto: el SRS IEEE 830, la presentación Pan-Click y el libro PL01 de recolección de información.

## 3.2 Técnicas identificadas en PL01
El PL01 plantea las siguientes técnicas y las marca como propuestas o etapas posteriores:
- Entrevista al propietario para conocer productos, pedidos, tortas, pagos y administración.
- Observación del proceso de recepción y registro de pedidos.
- Encuesta a clientes sobre frecuencia de compra, preferencia de pago, dispositivo y disposición a pedir en línea.
- Investigación documental sobre protección de datos, HTTPS y condiciones de proveedores de pago.
- Benchmarking de al menos tres sitios de panaderías o pastelerías.
- Revisión de documentos del negocio: catálogo, precios, imágenes, logo y colores.
- Prototipos/mockups en una etapa posterior para validar pantallas.

El PL01 advierte que el equipo aún debe confirmar las técnicas con el instructor. Las fechas aparecen por definir. Por ello, no se reportan entrevistas, encuestas ni observaciones como realizadas si no existe evidencia de su aplicación.

## 3.3 Instrumentos propuestos
El archivo PL01 incluye siete instrumentos: guía de entrevista al propietario; hoja de chequeo de observación; encuesta a clientes; guía de entrevista a clientes frecuentes; lista de verificación legal y técnica; matriz comparativa de sitios similares; y lista de entrega de información de la panadería.

## 3.4 Estado de la información recolectada
Las hojas de Tabulación, Reportes Gráficos y Análisis del libro PL01 no contienen resultados poblados en la información revisada. En consecuencia:
- No se afirma un número de encuestados.
- No se presentan porcentajes ni gráficos como resultados reales.
- La percepción de los clientes queda pendiente de medición.
- Las necesidades del negocio descritas en la presentación deben contrastarse con los instrumentos propuestos.

# 4. ANÁLISIS COMPARATIVO DE MODELOS DE PROCESO

Se compararon Cascada, Incremental, Scrum, XP, Prototipos desechables, Espiral, RUP y prácticas DevOps/DevSecOps. La matriz completa se encuentra en `../01_Matriz/01_matriz_maestra.md`; la evaluación ponderada, en `../01_Matriz/02_evaluacion_ponderada.md`.

## 4.1 Resultado de evaluación ponderada
| Modelo / enfoque | Puntaje propuesto |
|---|---:|
| Incremental | 91/100 |
| Scrum | 88/100 |
| Prototipos desechables | 84/100 |
| XP (prácticas) | 82/100 |
| DevOps/DevSecOps | 80/100 |
| RUP | 76/100 |
| Cascada | 60/100 |
| Espiral | 64/100 |

Las notas son una evaluación académica argumentada, no mediciones empíricas. Los pesos y calificaciones deben ser revisados por el equipo y el instructor.

## 4.2 Justificación de la selección
Se recomienda un ciclo de vida incremental gestionado con Scrum. Pan-Click tiene módulos funcionales diferenciados y el SRS permite agruparlos en entregas progresivas. La retroalimentación de la propietaria permite validar cada módulo antes de ampliar el alcance.

Scrum organiza el trabajo mediante Product Backlog, planificación, ejecución, revisión y retrospectiva. El enfoque incremental determina que cada entrega incorpore funcionalidades verificables. No son conceptos excluyentes: Scrum es el marco de gestión y el desarrollo incremental es la estrategia de construcción.

Se recomienda complementar con:
- **XP:** pruebas frecuentes, integración continua, refactorización y revisión por pares.
- **Prototipos desechables:** validar navegación, catálogo, carrito, tortas y panel antes de construir la versión funcional.
- **DevOps/DevSecOps:** control de versiones, automatización gradual, revisión de dependencias, protección de secretos y despliegues controlados.
- **Gestión de riesgos:** revisión periódica de pagos, privacidad, integridad de pedidos y dependencias externas.

# 5. PLAN DE DESARROLLO PROPUESTO

## 5.1 Organización por incrementos
| Incremento sugerido | Módulos / capacidades | Validación |
|---|---|---|
| I0 – Análisis y diseño | Requisitos, procesos, casos de uso, arquitectura y prototipo no funcional. | Revisión del cliente e instructor; alcance aprobado. |
| I1 – Base del sistema | Estructura web, base de datos, acceso y roles. | Pruebas de autenticación y permisos. |
| I2 – Catálogo | Productos, categorías, búsqueda y contenido. | Cliente valida catálogo, precios e imágenes. |
| I3 – Pedidos | Carrito, modificación, observaciones, recogida y medios de pago definidos. | Casos de prueba de pedido y manejo de interrupciones. |
| I4 – Tortas personalizadas | Formulario y carga de imagen de referencia. | Validación de campos y archivos permitidos. |
| I5 – Administración y reportes | Gestión de productos/precios y reportes gráficos e impresos. | Validación de operaciones y resultados de reportes. |
| I6 – Calidad y entrega | Pruebas integrales, seguridad, rendimiento, documentación y preparación de instalación. | Aprobación del cliente/instructor y autorización de despliegue. |

Los incrementos son una propuesta de organización funcional. Su ubicación exacta en los trimestres debe acordarse con el plan formativo.

## 5.2 Relación con el cronograma de cinco trimestres
La presentación establece: primer trimestre análisis y diseño; segundo trimestre base de datos y servidor local; tercero pruebas; cuarto instalación y servidores; quinto manual y servidor externo. El documento no sustituye esa planificación, sino que la conecta con entregas incrementales.

## 5.3 Eventos Scrum sugeridos
- Planificación del Sprint: seleccionar objetivo y trabajo viable.
- Daily Scrum: sincronizar avances y bloqueos, si el equipo puede mantener una reunión diaria.
- Revisión del Sprint: demostrar el incremento al cliente y recoger observaciones.
- Retrospectiva: acordar mejoras del proceso del equipo.
- Refinamiento del Product Backlog: aclarar y priorizar requisitos antes de planificarlos.

La duración de los Sprints y la disponibilidad de la propietaria deben definirse con el equipo y el instructor.

# 6. ROLES Y RESPONSABILIDADES

Los tres aprendices figuran en el SRS, pero sus roles individuales no están definidos. La siguiente distribución es una propuesta que debe aprobar el equipo:
- Jair Nicolas Alarcón Mora: análisis funcional y documentación de requisitos.
- Juan Camilo Jimenez Albor: diseño de interfaz y apoyo a arquitectura/implementación.
- Paula Andrea Mutis Pineda: diseño de datos, pruebas y documentación de calidad.
- Judith Milena Mera Felacio: cliente clave y posible Product Owner, responsable de aclarar prioridades del negocio y validar entregables.
- Edwin Albeiro Ramos Villamil: instructor/revisor del proceso formativo.

Los tres aprendices colaboran como equipo de desarrollo. La asignación de tareas no implica que cada persona trabaje exclusivamente en una disciplina.

# 7. ARQUITECTURA LÓGICA

La presentación del proyecto plantea arquitectura web modular de tres capas: cliente, API y base de datos relacional. El backend y la tecnología concreta están por definir. La arquitectura de referencia se describe en `../03_Diagramas/04_arquitectura_logica.md`.

Capas:
1. Presentación: interfaz web adaptable para clientes y administradores.
2. Aplicación: API y módulos de autenticación, catálogo, pedidos, tortas, reportes y contacto.
3. Datos: base de datos relacional para usuarios, productos, categorías, pedidos y solicitudes.

Servicios externos previstos: correo electrónico y proveedor de pagos. Sus proveedores no están seleccionados en la documentación disponible.

# 8. CALIDAD, PRUEBAS Y SEGURIDAD

## 8.1 Estrategia de pruebas
| Tipo de prueba | Aplicación en Pan-Click | Requisitos relacionados |
|---|---|---|
| Unitarias | Validación de formularios, precios, cantidades, reglas del carrito. | RF9–RF15, RNF14 |
| Integración | API con base de datos, correo y proveedor de pago en ambiente de pruebas. | RF2, RF10, RNF8 |
| Funcionales | Recorrido de registro, acceso, catálogo, pedido, torta y administración. | RF1–RF17 |
| Autorización | Verificar que el cliente no pueda ejecutar funciones administrativas. | RNF6 |
| Seguridad | HTTPS, validación de entradas, control de archivos, protección de credenciales y revisión de dependencias. | RNF4, RNF5, RNF7 |
| Rendimiento | Medir carga de páginas y concurrencia bajo condiciones documentadas. | RNF1, RNF2, RNF3 |
| Fiabilidad | Simular interrupciones/reintentos y verificar que un pedido no se pierda ni duplique. | RNF8 |
| Aceptación | Cliente revisa que las funciones correspondan a las necesidades acordadas. | Todos los RF priorizados |

## 8.2 Seguridad y privacidad
El SRS exige HTTPS, protección frente a ataques comunes, restricción por roles y cumplimiento de la Ley 1581 de 2012. Se recomienda recopilar solo los datos necesarios, informar finalidad, obtener autorizaciones aplicables, definir retención y limitar accesos. Antes de operar con datos reales, el equipo y el negocio deben revisar la política de tratamiento y obligaciones legales vigentes.

Para pagos, se debe preferir la integración documentada del proveedor seleccionado y evitar almacenar datos sensibles de tarjetas en la aplicación. La solución final depende del proveedor y su documentación.

## 8.3 DevOps / DevSecOps
Se propone Git como control de versiones, revisión por pares, pruebas automatizadas graduales, revisión de dependencias y despliegue primero en ambiente de pruebas. No se afirma que el pipeline ya esté implementado. La publicación en un servidor externo requiere autorización y disponibilidad de infraestructura.

# 9. MATRIZ DE RIESGOS

La matriz detallada se encuentra en `../01_Matriz/03_matriz_riesgos.md`. Los riesgos de mayor prioridad inicial son: requisitos incompletos; falta de entrega de catálogo e identidad visual; alcance excesivo; integración de pagos; privacidad y seguridad; y pérdida o duplicación de pedidos.

Se recomienda revisar probabilidad e impacto durante cada Sprint, asignar responsables y registrar decisiones y acciones de mitigación.

# 10. ENTREGABLES Y CRITERIOS DE ACEPTACIÓN

| Entregable | Criterio de aceptación propuesto |
|---|---|
| Documento de requisitos | RF/RNF revisados, trazables y aprobados por cliente/instructor. |
| Diagramas de procesos y casos de uso | Representan los procesos y actores acordados. |
| Prototipo no funcional | Pantallas principales navegables o representadas; rotulado como prototipo. |
| Diseño de base de datos | Entidades y relaciones coherentes con módulos y reglas aprobadas. |
| Incrementos funcionales | Funciones priorizadas implementadas y demostrables, con pruebas asociadas. |
| Plan y evidencias de pruebas | Casos, resultados, defectos y correcciones registrados. |
| Manuales | Instrucciones para cliente/administrador y documentación técnica básica. |
| Preparación de instalación | Entorno configurado, respaldo y autorización de publicación cuando corresponda. |

# 11. INFORMACIÓN PENDIENTE Y DECISIONES POR CONFIRMAR

1. Confirmar roles individuales de los tres aprendices y completar responsables de requisitos.
2. Definir duración de Sprints y disponibilidad de la propietaria para revisiones.
3. Completar aplicación de entrevistas, observación y encuesta; definir tamaño de muestra.
4. Tabular los resultados reales en PL01 y redactar el análisis a partir de esos datos.
5. Recibir catálogo, precios, imágenes, logo, colores, datos de contacto y horarios.
6. Definir proveedor de correo y proveedor de pagos.
7. Seleccionar backend, motor de base de datos, hosting y herramientas.
8. Elaborar y validar mockups/prototipos.
9. Confirmar criterios de prueba para los objetivos de 100 usuarios concurrentes y carga menor a cinco segundos.
10. Validar obligaciones aplicables de comercio electrónico, protección de datos y consumidor antes de operar.

# 12. CONCLUSIONES

Pan-Click cuenta con una definición inicial de alcance y requisitos que permite organizar el desarrollo por módulos. El enfoque incremental, gestionado con Scrum, se ajusta a la posibilidad de validar progresivamente el catálogo, los pedidos, las tortas personalizadas y los reportes con la propietaria del negocio.

Las prácticas de XP, prototipado y DevOps/DevSecOps complementan la propuesta al fortalecer pruebas, validación temprana, control de versiones y seguridad. La selección metodológica es una propuesta académica que debe ratificarse con el instructor y el cliente.

La documentación disponible todavía deja decisiones abiertas: tecnologías, proveedores externos, prototipos, responsables, fechas y resultados de recolección de información. Por eso, este documento distingue entre requisitos definidos, propuestas y actividades pendientes, sin presentar el sistema como terminado.

# 13. REFERENCIAS Y FUENTES

- IEEE. (1998). *IEEE Std 830-1998: Recommended Practice for Software Requirements Specifications*. Referencia consignada en el SRS del proyecto.
- Congreso de la República de Colombia. (2012). *Ley 1581 de 2012: Disposiciones generales para la protección de datos personales*. Referencia consignada en el SRS; verificar reglamentación y obligaciones vigentes antes de la puesta en operación.
- SENA. *PL02 – Especificación de Requisitos – IEEE 830*, plantilla referenciada en el SRS.
- Equipo Pan-Click. (noviembre de 2026). *Pan-Click – Especificación de requisitos de software*, versión 1.0 borrador.
- Equipo Pan-Click. (25 de noviembre de 2026). *Presentación del Proyecto Pan-Click – La Fontana*.
- Equipo Pan-Click. (25 de noviembre de 2026). *PL01 – Recolección de Información – La Fontana*, versión 0100.

