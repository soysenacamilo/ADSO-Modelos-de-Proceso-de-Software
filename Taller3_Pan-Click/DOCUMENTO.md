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



---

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


---

# 02. Evaluación ponderada de modelos y enfoques

## Método
Escala de calificación: 1 = muy bajo, 2 = bajo, 3 = aceptable, 4 = alto, 5 = muy alto.  
Puntuación final = suma de (peso del criterio × calificación / 5). Resultado expresado sobre 100.

| Criterio | Peso |
|---|---:|
| Ajuste al tamaño y experiencia del equipo | 15 |
| Capacidad de gestionar cambios y retroalimentación | 20 |
| Entrega progresiva y validación temprana | 20 |
| Control de riesgos, calidad y seguridad | 15 |
| Compatibilidad con los cinco trimestres y entregables académicos | 15 |
| Claridad documental y trazabilidad | 15 |
| **Total** | **100** |

## Calificaciones propuestas

| Modelo / enfoque | Equipo (15) | Cambios (20) | Incrementos (20) | Riesgo/calidad (15) | Cronograma (15) | Trazabilidad (15) | Total /100 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Incremental | 4 | 5 | 5 | 4 | 5 | 4 | **91** |
| Scrum | 4 | 5 | 5 | 4 | 4 | 4 | **88** |
| Prototipos desechables | 4 | 5 | 4 | 3 | 5 | 4 | **84** |
| XP (prácticas) | 3 | 5 | 5 | 4 | 4 | 3 | **82** |
| DevOps/DevSecOps | 3 | 4 | 4 | 5 | 4 | 4 | **80** |
| RUP | 3 | 3 | 4 | 4 | 4 | 5 | **76** |
| Cascada | 4 | 2 | 1 | 3 | 4 | 5 | **60** |
| Espiral | 2 | 4 | 3 | 5 | 2 | 3 | **64** |

## Comprobación de ejemplo
Incremental = (15×4 + 20×5 + 20×5 + 15×4 + 15×5 + 15×4) / 5 = 91 puntos.

## Interpretación
Incremental obtiene la mayor puntuación por permitir construir y validar módulos separados y ajustarse al cronograma académico. Scrum queda muy cerca y se recomienda como marco de gestión del equipo. La puntuación de Scrum no significa que Scrum sea un ciclo de vida alternativo al incremental: cumplen funciones complementarias.

## Nota de validez
Las calificaciones son juicio técnico-académico propuesto a partir de la información disponible en los archivos Pan-Click. No son datos de encuesta ni resultados de una evaluación oficial. El equipo y el instructor deben ratificar los pesos y notas.


---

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


---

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


---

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


---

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


---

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


---

# Fuentes y trazabilidad del análisis

## Fuentes entregadas por el equipo
| Fuente | Contenido identificado | Uso en este paquete | Estado / limitación |
|---|---|---|---|
| `Pan-Click_SRS_IEEE830.docx` | Alcance, usuarios, interfaces, 17 RF, 14 RNF, restricciones, dependencias y evolución. | Base de requisitos, arquitectura lógica, riesgos y trazabilidad. | Borrador v1.0; responsables, tecnologías, proveedores y mockups pendientes. |
| `Presentación_del_Proyecto_Pan-Click_La_Fontana_3601847 (1).pptx` | Problema, objetivos, justificación, módulos, exclusiones y cronograma de cinco trimestres. | Contexto, alcance y plan de entregas. | Declara que hallazgos de entrevista/encuesta deben confirmarse; muestra tamaño de encuesta como [N]. |
| `PL01_-_Recolección_de_Información_La_Fontana.xlsx` | Planeación, técnicas, instrumentos y hojas de tabulación, reportes y análisis. | Plan de recolección y estado de evidencias. | Técnicas marcadas como propuesta; fechas por definir; hojas de tabulación/análisis sin resultados consignados. |

## Correspondencia entre requisitos y módulos
| Módulo | Requisitos SRS | Relación con objetivo / alcance |
|---|---|---|
| Acceso y cuentas | RF1–RF2 | Usuarios y recuperación de contraseña. |
| Navegación y catálogo | RF3–RF5, RF8 | Consulta de productos, búsqueda y contenido multimedia. |
| Administración | RF6, RF17, RNF6, RNF13 | Gestión de productos, categorías, precios, contenido y reportes. |
| Pedidos y pagos | RF9–RF13, RNF8 | Carrito, medios de pago, modificación, recogida y observaciones. |
| Tortas personalizadas | RF14–RF15 | Encargo con atributos e imagen de referencia. |
| Contacto e idiomas | RF7, RF16 | Comunicación y disponibilidad multilingüe. |
| Calidad transversal | RNF1–RNF14 | Rendimiento, seguridad, privacidad, fiabilidad, usabilidad y mantenibilidad. |

## Información que no debe darse por confirmada
- No se encontraron resultados tabulados de encuestas en el archivo PL01.
- Las entrevistas y observaciones aparecen como técnicas planeadas/propuestas; no se presentan actas o resultados verificables.
- El número de encuestados está pendiente.
- El proveedor de pago, servicio de correo, stack de backend y hosting están por definir.
- El material de catálogo, precios, logo y colores debe ser confirmado/entregado por la panadería.
- Los prototipos se mencionan como pendientes en el SRS.
- No hay evidencia en los archivos de que el sistema esté programado, probado en producción o desplegado.

## Nota de privacidad
Los archivos fuente contienen datos de contacto personales de aprendices y personas del negocio. Este paquete evita reproducir correos y teléfonos en el documento técnico. Para una publicación abierta del repositorio, revisar y retirar datos personales no necesarios.
