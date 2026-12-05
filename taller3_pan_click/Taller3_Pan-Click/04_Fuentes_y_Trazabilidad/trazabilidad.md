# Fuentes y trazabilidad del análisis

## Fuentes del proyecto
| Fuente | Contenido identificado | Uso en este paquete | Estado / limitación |
|---|---|---|---|
| `02_Documento_Tecnico/Documento_Tecnico_Pan-Click.docx` / `.pdf` | Documento técnico v2.0 (depurado): problema, justificación, alcance, proceso actual, 15 RF, 14 RNF, modelo de proceso, incrementos, pruebas y riesgos. | Documento base de este paquete. | Versión 2.0 del 5 de diciembre de 2026. |
| `Anexos_Fuentes/Pan-Click_SRS_IEEE830.docx` | Alcance, usuarios, interfaces, 17 RF, 14 RNF, restricciones, dependencias y evolución. | Base de requisitos, arquitectura lógica, riesgos y trazabilidad. | Borrador v1.0; responsables, tecnologías, proveedores y mockups pendientes. |
| `Anexos_Fuentes/Presentacion_del_Proyecto_Pan-Click_La_Fontana.pptx` | Problema, objetivos, justificación, módulos, exclusiones y cronograma de cinco trimestres. | Contexto, alcance y plan de entregas. | Declara que los hallazgos de entrevista/encuesta deben confirmarse; muestra el tamaño de la encuesta como [N]. |
| `Anexos_Fuentes/PL01_Recoleccion_de_Informacion_La_Fontana.xlsx` | Planeación, técnicas, instrumentos y hojas de tabulación, reportes y análisis. | Plan de recolección y estado de evidencias. | Técnicas marcadas como propuesta; fechas por definir; hojas de tabulación/análisis sin resultados consignados. |

## Correspondencia entre numeración del SRS y del documento técnico v2.0
El documento técnico v2.0 reúne los requisitos en **15 RF** (el SRS tiene 17). Los RNF1–RNF14 no cambian.

| Documento técnico v2.0 | SRS IEEE 830 | Observación |
|---|---|---|
| RF1–RF6 | RF1–RF6 | Sin cambios. |
| — | RF7 (varios idiomas) | No figura como RF en la v2.0, pero se mantiene en el alcance (sección 6.1). |
| RF7 | RF8 (contenido multimedia) | |
| RF8 | RF9 (carrito) | |
| RF9 | RF10 (medios de pago) | |
| RF10 | RF11 (modificar pedido) | |
| RF11 | RF12 (tiempo de recogida) | |
| RF12 | RF13 (observaciones) | |
| RF13 | RF14 + RF15 (formulario de tortas e imagen de referencia) | Fusionados. |
| RF14 | RF16 (contacto) | |
| RF15 | RF17 (administración de productos, categorías y precios) | |

## Correspondencia entre requisitos y módulos (numeración v2.0)
| Módulo | Requisitos | Relación con objetivo / alcance |
|---|---|---|
| Acceso y cuentas | RF1–RF2 | Usuarios y recuperación de contraseña. |
| Navegación y catálogo | RF3–RF5, RF7 | Consulta de productos, búsqueda y contenido multimedia. |
| Administración y reportes | RF6, RF15, RNF6, RNF13 | Gestión de productos, categorías, precios, contenido y reportes. |
| Pedidos y pagos | RF8–RF12, RNF8 | Carrito, medios de pago, modificación, recogida y observaciones. |
| Tortas personalizadas | RF13 | Encargo con atributos e imagen de referencia. |
| Contacto | RF14 | Comunicación con el negocio. |
| Calidad transversal | RNF1–RNF14 | Rendimiento, seguridad, privacidad, fiabilidad, usabilidad y mantenibilidad. |

## Información que no debe darse por confirmada
- Resultados de entrevistas, encuestas u observaciones: el PL01 no contiene datos tabulados.
- Tecnologías de backend, base de datos, hosting, proveedor de pago y proveedor de correo: por definir.
- Roles individuales del equipo: son una propuesta por confirmar.
- Disponibilidad en varios idiomas: está en el alcance, pero no tiene un RF propio en la v2.0.
- Instrumentos de recolección: el documento v2.0 lista 6; el PL01 propone 7 (incluye la guía de entrevista a clientes frecuentes).
