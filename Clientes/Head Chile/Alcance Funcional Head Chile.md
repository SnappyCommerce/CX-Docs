> Fuente: Relevamiento_Funcional_HeadChile_Legacy_v3 (proyecto "Codigos relevamiento" en claude.ai), armado desde la config legacy del bot "Head" (bot 2526, tienda Head Chile 2581), las definiciones de Gen 6 y el QA del 11/12/2026.

**Snappy Commerce**

# Análisis Funcional — Head Chile, Agente IA

*Head Chile Bot · Relevamiento del bot legacy y definiciones para la migración a Gen 6*

## Cómo usar este documento

Este documento releva el comportamiento del bot legacy de Head Chile (flujos, orquestador, configuración global y base de conocimientos) y deja definido qué se migra a Gen 6, qué cambia y qué no se migra.

Sirve para validar con el cliente, detectar vacíos e inconsistencias y tener cada flujo documentado antes de armar el aiEngineConfig Gen 6.

*Las notas marcadas con ⚠ señalan puntos a confirmar o brechas. Los hallazgos y pendientes se listan al final.*

## Datos de la tienda

| Dato | Legacy (tienda 2581) | Gen 6 de testeo (tienda 3819) |
| :-: | :-: | :-: |
| Nombre | Head Chile | Head Chile (Gen 6), creada 11/12/2026 |
| Bot | "Head" (2526) | "Head Chile" (3710) |
| Web | https://www.headchile.com/ | ídem |
| Email | contacto@headchile.com | ídem |
| País / zona horaria | CL · America/Santiago | ⚠ AR · sin zona horaria (el horario de asistencia usa un calendario en America/Santiago) |
| Idioma / moneda | es · es_CL · CLP | — |
| Canales con bot | Web y WhatsApp. Instagram y Facebook sin bot | — |
| Integraciones activas | magento, magento24, enviame, woowup, whatsapp, googleAnalytics, openAi | Magento (2.3) y catálogo por Integraciones 2 (498 productos sincronizados) |

## Sobre Head Chile (según la web)

- Marca de equipaje: maletas, mochilas (viaje, ejecutivas, outdoor, urbanas, infantiles), packs escolares, bolsos y accesorios.
- Tiendas físicas en todo Chile (listado en https://www.headchile.com/tiendas).
- Despacho a $2.990, gratis sobre $55.000. Envíos a Chile continental, de lunes a viernes, sin fines de semana ni feriados.
- La web informa que por ahora no hay retiro en tienda.
- Cambios y devoluciones por Reversso (https://head.reversso.cl/), en tiendas o por contacto@headchile.com. Servicio técnico propio.

# Definiciones para Gen 6

## Criterios del cliente

| Requisito | Origen | Cómo se cubre en Gen 6 |
| :-: | :-: | :-: |
| **Agrupar la respuesta:** a un mismo mensaje del cliente se responde en un solo mensaje, sin partir la respuesta en varios | Cliente (costos de WhatsApp por las nuevas políticas de Meta) | Instrucciones del agente. ⚠ No hay un parámetro en el schema Gen 6 para forzarlo. Brechas de plataforma: el carrusel sale siempre como mensaje aparte del texto, y las cards piden el contacto en 2 mensajes (aviso fijo + pregunta) |
| **No pedir campos adicionales** (fotos, número de pedido, boleta, explicación de la falla, etc.) | Cliente (mismo motivo) | Ningún flujo lleva campos adicionales. Para derivar solo se pide el **teléfono** (si el canal ya lo trae, no se pide). Email y nombre son opcionales |
| **Ningún flujo crea un caso directo** | Tomas | Los flujos piden asistencia: **derivan en vivo dentro de horario y crean ticket fuera de horario** |
| **Bot apagado al pedir asistencia:** cuando el cliente pide o recibe asistencia de una persona, el bot deja de responder en esa conversación | Cliente | Configuración de comportamiento del bot en la plataforma (`botlessOnAssistanceRequest` y `botlessOnTransfer` activos). No es parte del aiEngineConfig |

## Configuración global

| Elemento | Legacy | Gen 6 |
| :-: | :-: | :-: |
| Búsqueda de producto (productSearch) | DESACTIVADO | **ACTIVADO** |
| Recomendación de producto (productRecommendation) | ACTIVADO | ACTIVADO |
| Menús | Menú principal y 5 submenús | **No hay menús** |
| Base de conocimiento | 55 FAQs + Conocimientos | **Conocimientos generados desde 11 URLs de headchile.com** (ver Base de conocimientos). En la primera etapa de prueba **no se cargan FAQs** |
| Promociones (promotions) | DESACTIVADO (7 promociones cargadas, todas vencidas) | DESACTIVADO. No se migran las promociones vencidas |
| Seguimiento de pedido (orderTracking) | DESACTIVADO (respondía con FAQ) | DESACTIVADO: se responde con el conocimiento de la web (página Sigue tu compra). Guardrail `orderStatusClaim` desactivado: sin herramientas de pedidos reescribía la respuesta pidiendo el número de pedido |
| Carrito, checkout, factura, stock por sucursal | DESACTIVADO | DESACTIVADO. El bot **no busca facturas** ni boletas |
| Crear contacto | firstName, email, phone + campo "Número de pedido" | Solo **teléfono** (obligatorio si el canal no lo trae). Email y nombre opcionales. Sin número de pedido |
| Asistencia humana | contacto siempre · escalar en horario · ticket fuera de horario · `flow:outOfHours` (flujo inexistente) | contacto siempre · escalar en horario · ticket fuera de horario. Sector `support`, motivo `other` (configurado también en la plataforma) |
| Horario de asistencia | L–M 9:00–17:00 · X–V 9:00–16:00 (America/Santiago) | Calendario de la tienda 3819: **lunes y martes 9:00–17:30, miércoles a viernes 9:00–16:30** (America/Santiago) |
| Instrucciones del agente | No había (el flujo NoDigas hacía de prompt) | Tuteo chileno neutro, respuesta en un solo mensaje, no inventar datos, ofrecer ayuda de una persona si no tiene la información, 23 kg = maleta talla L |
| Embudo de búsqueda | — | Una sola pregunta por turno, primero talla y después color. Sinónimos: 23 kg, cabina, carry-on, maleta para avión, mochila escolar, mochila para notebook/laptop, banano |

## Flujos que se migran

Todas las cards derivan al **sector default** (`support`). El motivo queda como anotación de la conversación.

| Flujo | Activadores | Comportamiento en Gen 6 | Asistencia (sector · motivo) | Cambio respecto del legacy |
| :-: | :-: | :-: | :-: | :-: |
| **Cambios** | **Sí activa:** pedir el cambio de un producto comprado (color, talla, otro modelo).<br>**No activa:** preguntas de política o plazo, devoluciones, producto con falla. | Informa en un mensaje la política de cambio del conocimiento (30 días, requisitos, tienda física con boleta o contacto@headchile.com) y pide asistencia: en horario deriva en vivo, fuera de horario crea ticket. Sin campos adicionales | support · returns | Antes creaba ticket directo y pedía el número de pedido |
| **ServicioTecnico** | **Sí activa:** producto dañado, defectuoso o con falla ("se despegó la correa", "la cremallera no funciona").<br>**No activa:** cambio por preferencia, devolución, pérdida, demora del envío, daño de la aerolínea. | Pide asistencia (en horario deriva, fuera de horario ticket). **No pide fotos, boleta, número de pedido ni explicación.** | support · returns | Antes creaba ticket directo con 4 campos (3 archivos) |
| **VentasEmpresas** *(une Venta y Cotizar)* | **Sí activa:** ventas institucionales o por mayor, empresas, cotización de 30 unidades o más del mismo producto, contacto comercial.<br>**No activa:** compra de usuario final o de menos de 30 unidades, stock, búsqueda de productos. | Pide asistencia (en horario deriva, fuera de horario ticket). | support · sales | En el legacy eran dos flujos superpuestos: Venta (menú) y Cotizar (asistencia) |
| **ColaboracionesYAuspicios** | **Sí activa:** auspicios, colaboraciones, influencers.<br>**No activa:** compras, promociones, reclamos. | Pide asistencia (en horario deriva, fuera de horario ticket). No pide que el cliente cuente su propuesta. | support · other | Antes enviaba una FAQ que pedía "coméntanos qué tienes en mente" |
| **SeguimientoPedido** *(ex PedidosPinflag)* | **Sí activa:** estado del pedido, cuándo llega. | Responde con el conocimiento de la web: plazos y link https://headchile.com/sigue-tu-pedido. No pide número de pedido. | — | Antes respondía con una FAQ |
| **RetiroEnTienda** | **Sí activa:** retirar el pedido en tienda o sucursal.<br>**No activa:** envío a domicilio, ubicación de tiendas, cambios. | Responde con el conocimiento de la web: por ahora no hay retiro en tienda. | — | El legacy ofrecía retiro en tiendas y Blue Express |

## Lo que no se migra

| Elemento | Motivo |
| :-: | :-: |
| Flujos de búsqueda por categoría: Maleta23KG, ConsultaMochilaGenera, ConsultaMaletaGenerica, MochilasDeViaje, MochilasEjecutivas, MochilasOutdoor, MochilasUrbanas, MochilasInfantiles, MochilasPack | Los reemplazan la búsqueda y la recomendación de productos. La equivalencia "maleta de 23 kg = talla L" pasa a las instrucciones y a los sinónimos de búsqueda |
| QueTipoDeProducto | Estaba apagado y lo cubre la búsqueda de productos |
| NoDigas | Se elimina |
| MenúPrincipal y todos los menús | En Gen 6 no hay menús |
| AsistenciaNotificacion ("Reconectar") | El pedido de hablar con una persona lo toma la derivación de la plataforma |
| FAQs | No se cargan en la primera etapa: el bot usa los conocimientos generados desde la web |
| Promociones vencidas | Todas vencieron (la última el 31/12/2025) |
| Calu Bags | Queda para una segunda etapa |

## Derivación a humano y horarios

| Caso | Gen 6 |
| :-: | :-: |
| Cambio de producto | Asistencia · support · returns |
| Falla o servicio técnico | Asistencia · support · returns |
| Ventas a empresas o cotizaciones de 30+ unidades | Asistencia · support · sales |
| Colaboraciones y auspicios | Asistencia · support · other |
| Pedido explícito de hablar con una persona | Derivación de la plataforma · support · other |
| El bot no tiene la información | Ofrece ayuda de una persona del equipo o informa el canal de contacto de la web |
| Devoluciones, producto en mal estado, pedido incompleto, cobrado y rechazado, cancelar o modificar un pedido | Se responden con el conocimiento de la web (procedimiento y canal de contacto) y, si el cliente lo pide, derivación general. ⚠ A confirmar si alguno necesita flujo propio |

**Regla para todos:** dentro de horario deriva en vivo; fuera de horario crea ticket. Ningún flujo crea un caso directo ni pide campos adicionales. Para derivar solo se pide el teléfono si el canal no lo trae.

**Después de derivar:** el bot se apaga en esa conversación y no responde más mensajes.

**Horario de asistencia:** lunes y martes 9:00–17:30, miércoles a viernes 9:00–16:30 (America/Santiago), según el calendario de la tienda.

## Base de conocimientos

**Gen 6:** conocimientos generados desde estas URLs de headchile.com:

| URL | Contenido |
| :-: | :-: |
| https://www.headchile.com/ | Home: despacho, cuotas, garantía y servicio técnico |
| https://www.headchile.com/cambios-devoluciones | Cambios (30 días), devolución de dinero, requisitos, Reversso |
| https://www.headchile.com/despacho | Costo, plazos, días de entrega, seguimiento |
| https://www.headchile.com/preguntas-frecuentes | Pagos, cupones, retiro, canales de atención |
| https://www.headchile.com/terminos-y-condiciones | Plazos por región, retracto, garantía legal |
| https://www.headchile.com/rompieron-tu-equipaje | Reclamos a aerolíneas y buses, exclusiones de garantía |
| https://www.headchile.com/por-que-elegir-head | Garantía, servicio técnico, medios de pago |
| https://www.headchile.com/maletas/personalizacion | Personalización con iniciales |
| https://www.headchile.com/contact | Canales de contacto |
| https://www.headchile.com/regalos-corporativos-institucionales-head | Regalos corporativos |
| https://www.headchile.com/sigue-tu-pedido | Seguimiento de pedidos |

⚠ **Brecha:** el CDN de headchile.com bloqueó al lector de URLs de Snappy ("405 Not allowed", Error 54113) y los conocimientos se guardaron vacíos. Forzando una nueva lectura volvieron a cargar el 11/12, pero se pidió a Head que habilite a Snappy de forma permanente para la actualización diaria.

**Legacy (solo como referencia para validar los conocimientos):**

| Tema | Datos que informaban las FAQs |
| :-: | :-: |
| Medios de pago | Webpay, Getnet, MercadoPago, VentiPay. Rechazo con cobro: reembolso automático en 5 a 7 días hábiles |
| Envíos | Chile continental, lunes a viernes. Despacho en 2 días hábiles (2 a 4 en eventos). $2.990 a todo Chile, gratis sobre un monto. Couriers: 99 minutos y FEDEX |
| Cambios | 30 días corridos desde la recepción, sin uso, con etiquetas. Falla de fábrica: hasta 90 días. Por Reversso o en tiendas |
| Devolución de dinero | Solo compras web, por https://www.headchile.com/contacto. Las tiendas no devuelven dinero |
| Garantía | Fallas de fabricación. Fuera de garantía, reparación con presupuesto |
| Boleta | Va física en el paquete |
| Otros | CV, ventas institucionales, Calu Bags, línea waterproof, equipaje dañado en viaje |

## Requerimientos No Funcionales

- Responder cada mensaje del cliente en un solo mensaje (pedido del cliente).
- No pedir datos ni archivos más allá del teléfono para derivar.
- Tono: español de Chile con tuteo neutro, sin voseo ni modismos, y como máximo un emoji por mensaje.
- No inventar precios, stock, plazos ni políticas que no estén en los conocimientos o en el catálogo.

## Hallazgos y puntos abiertos

**Del legacy**

- `flow:outOfHours` apuntaba a un flujo inexistente. No se migra.
- ServicioTecnico usaba el sector "tech support", que no existe. En Gen 6 todas las cards usan el sector default.
- Venta y Cotizar se superponían. En Gen 6 se unen en VentasEmpresas.

**De la web**

- La página /cambios-devoluciones dice 10 días para devolución de dinero en los requisitos y 15 días en el procedimiento.
- La web informa que por ahora no hay retiro en tienda, contra lo que ofrecía el legacy.

**Para Gen 6 (QA del 11/12/2026, ver `QA_HeadChile_Gen6_2026-12-11.md`)**

- Brechas de plataforma: el carrusel sale aparte del texto; las cards piden el contacto en 2 mensajes; textos fijos del motor en voseo ("¿Qué talle preferís?", "¿buscás otra cosa?"); las cards ignoran el `anyOf` de contacto; textos de confirmación de ticket con errores ("estaran", "pronto" junto a "el lunes a las 09:00").
- Motor: cuando el catálogo no trae un dato (litros, peso, medidas) el motor obliga a responder "En este momento no tenemos [lo pedido]" aunque el producto exista; el prompt no lo pisa. Se resuelve en gran parte con la tarea Snappy-4910 (atributos de ficha técnica de Magento: peso, dimensión, capacidad, garantía; material, porta notebook y otros atributos ya llegan como filtros).
- Motor: "mochila para el colegio" muestra un solo producto porque el motor descarta los que no dicen "colegio"; los sinónimos solo se usan cuando la búsqueda vuelve vacía.
- Plataforma: fuera de horario, después de crear el ticket, el bot sigue respondiendo (el apagado solo corre al derivar en vivo). A revisar en la configuración de comportamiento.
- Sin información de tiendas físicas: falta cargar /tiendas o las sucursales en la plataforma.
- Retiro en tienda: el bot no lo responde con certeza; la web no lo dice de forma explícita.
- Contenido de la web a corregir (para pedir a Head): plazo de despacho ("2 días hábiles" en la FAQ contra 2 a 8 en despacho y términos), devolución de dinero (10 contra 15 días), sin información de cómo llega la boleta, descripciones con código CSS (Mochila Gold y Escalade).
- Catálogo: la Maleta Amsterdam aparece dos veces en el carrusel.
- Resueltos en v3/v4: la card de cambios ya informa el procedimiento (umbral `minScore` 0.4); el embudo hace una sola pregunta; el bot ya no pide el número de pedido; las promociones se responden con el conocimiento sin inventar.
- ⚠ Tienda 3819 cargada como AR sin zona horaria (el calendario de asistencia sí está en America/Santiago).

## Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 11/12/2026 | v1 | Migración | Creación del documento a partir del legacy (tienda 2581, bot 2526) | Relevamiento previo a la migración a Gen 6 | Tomas |
| 11/12/2026 | v2 | Migración | productSearch activado. Sin menús. Se quitan los flujos de búsqueda por categoría, NoDigas y QueTipoDeProducto. Ningún flujo pide campos adicionales. Cambios y ServicioTecnico pasan a asistencia (en horario deriva, fuera de horario ticket). Venta y Cotizar se unen. Base de conocimiento: conocimientos desde la web, sin FAQs en la primera etapa. Respuesta en un solo mensaje | Pedidos del cliente (costos de WhatsApp) y definiciones de Tomas | Tomas / cliente |
| 11/12/2026 | v3 | Migración | Cards al sector default. Contacto solo por teléfono. Horario del calendario de la tienda (L–M 9:00–17:30, X–V 9:00–16:30). Bot apagado al pedir asistencia. No busca facturas. Tuteo chileno confirmado. Lista de URLs de conocimientos y brecha del CDN. Retiro en tienda según la web (no disponible). Cambios: la card solo deriva. Hallazgos del QA | Definiciones de Tomas y del cliente, y QA del 11/12 | Tomas / cliente |
| 11/12/2026 | v4 | Migración | Cambios: la card informa la política del conocimiento antes de derivar. Seguimiento de pedido: guardrail `orderStatusClaim` desactivado (pedía el número de pedido). Embudo: una pregunta por turno, talla y después color; sinónimos nuevos. Hallazgos de la regresión del 11/12 (motor, plataforma y contenido de la web) | Pedido de Tomas, prueba d85b43bc-5cfb-4b7e-abf2-462f708cfb4d y regresión de 28 tests con la config v3 | Tomas |
