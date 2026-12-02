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
