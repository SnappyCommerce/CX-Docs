> Fuente: Relevamiento_Funcional_HeadChile_Legacy_v2_2026-12-11.md (proyecto "Codigos relevamiento" en claude.ai), armado desde la config legacy del bot "Head" (bot 2526, tienda Head Chile 2581) y las definiciones de Gen 6 del 11/12/2026.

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
| País / zona horaria | CL · America/Santiago | ⚠ AR · sin zona horaria |
| Idioma / moneda | es · es_CL · CLP | — |
| Canales con bot | Web y WhatsApp. Instagram y Facebook sin bot | — |
| Integraciones activas | magento, magento24, enviame, woowup, whatsapp, googleAnalytics, openAi | ⚠ ninguna |

## Sobre Head Chile (según FAQs y Conocimientos del legacy)

- Marca de equipaje: maletas, mochilas (viaje, ejecutivas, outdoor, urbanas, infantiles), packs escolares, bolsos y accesorios. Para carteras deriva a la marca Calu Bags.
- 61 tiendas físicas en todo Chile.
- Envíos solo a Chile continental, de lunes a viernes. Retiro en tiendas Head y en puntos Blue Express.
- Cambios y devoluciones por la plataforma Reversso o en tiendas. Servicio técnico propio.

# Definiciones para Gen 6

## Criterios del cliente

| Requisito | Origen | Cómo se cubre en Gen 6 |
| :-: | :-: | :-: |
| **Agrupar la respuesta:** a un mismo mensaje del cliente se responde en un solo mensaje, sin partir la respuesta en varios | Cliente (costos de WhatsApp por las nuevas políticas de Meta) | Instrucciones del agente. ⚠ No hay un parámetro en el schema Gen 6 para forzarlo. `interruption.debounceMs` existe, pero junta los mensajes **entrantes** del cliente, no las respuestas. Validar en QA y, si el bot igual parte las respuestas, tratarlo como brecha de plataforma |
| **No pedir campos adicionales** (fotos, número de pedido, boleta, explicación de la falla, etc.) | Cliente (mismo motivo) | Ningún flujo lleva campos adicionales. Los campos de las tools de ticket y asistencia se marcan como `optional` (nunca se piden; se completan solo si ya se conocen) |
| **Ningún flujo crea un caso directo** | Tomas | Los flujos que antes creaban ticket (Cambios, ServicioTecnico) piden asistencia: **derivan en vivo dentro de horario y crean ticket fuera de horario** |

## Configuración global

| Elemento | Legacy | Gen 6 |
| :-: | :-: | :-: |
| Búsqueda de producto (productSearch) | DESACTIVADO | **ACTIVADO** |
| Recomendación de producto (productRecommendation) | ACTIVADO | ACTIVADO |
| Menús | Menú principal y 5 submenús | **No hay menús** |
| Base de conocimiento | 55 FAQs + Conocimientos | **Conocimientos generados desde https://www.headchile.com/**. En la primera etapa de prueba **no se cargan las FAQs** en la tienda 3819 |
| Promociones (promotions) | DESACTIVADO (7 promociones cargadas, todas vencidas) | ⚠ A definir. No se migran las promociones vencidas |
| Seguimiento de pedido (orderTracking) | DESACTIVADO (respondía con FAQ) | ⚠ A definir según la integración de envíos. Mientras tanto se responde con el conocimiento de la web |
| Carrito, checkout, factura, stock por sucursal | DESACTIVADO | DESACTIVADO (sin cambios pedidos) |
| Crear contacto | firstName, email, phone + campo "Número de pedido" | Sin el campo "Número de pedido". ⚠ Confirmar si se mantienen nombre, email y teléfono (en WhatsApp el teléfono ya se conoce y no se pide) |
| Asistencia humana | contacto siempre · escalar en horario · ticket fuera de horario · `flow:outOfHours` (flujo inexistente) | contacto siempre · escalar en horario · ticket fuera de horario. Sin `flow:outOfHours` |
| Horario de asistencia | L–M 9:00–17:00 · X–V 9:00–16:00 (America/Santiago) | Lo define la plataforma en la tienda 3819. ⚠ Hoy no está cargado; confirmar el horario real (ver contradicción con la FAQ de contacto) |
| Instrucciones del agente | No había (el flujo NoDigas hacía de prompt) | Tono, respuesta en un solo mensaje, no inventar datos, derivar si no tiene la información, 23 kg = maleta talla L. ⚠ Tono a confirmar (tuteo chileno) |

## Flujos que se migran

| Flujo | Activadores | Comportamiento en Gen 6 | Asistencia (sector · motivo) | Cambio respecto del legacy |
| :-: | :-: | :-: | :-: | :-: |
| **Cambios** | **Sí activa:** pedir el cambio de un producto comprado (color, talla, otro modelo).<br>**No activa:** preguntas de política o plazo, devoluciones, producto con falla. | Informa el procedimiento de cambio desde los conocimientos (Reversso o tienda) y pide asistencia: en horario deriva en vivo, fuera de horario crea ticket. Sin campos adicionales. | cambios · exchanges&returns | Antes creaba ticket directo y pedía el número de pedido |
| **ServicioTecnico** | **Sí activa:** producto dañado, defectuoso o con falla ("se despegó la correa", "la cremallera no funciona").<br>**No activa:** cambio por preferencia, devolución, pérdida, demora del envío. | Pide asistencia: en horario deriva en vivo, fuera de horario crea ticket. **No pide fotos, boleta, número de pedido ni explicación.** | techsupport · other | Antes creaba ticket directo con 4 campos (3 archivos) y usaba el sector inexistente "tech support" |
| **VentasEmpresas** *(une Venta y Cotizar)* | **Sí activa:** ventas institucionales o por mayor, empresas, cotización de 30 unidades o más del mismo producto, contacto comercial.<br>**No activa:** compra de usuario final o de menos de 30 unidades, stock, búsqueda de productos. | Pide asistencia (en horario deriva, fuera de horario ticket). ⚠ Confirmar si además se informa el link de ventas institucionales (en el legacy era un sitio wixsite). | ⚠ sector a confirmar · ⚠ motivo a confirmar (la tienda tiene `wholeSale` y `quoteRequest`; el legacy no usaba motivo) | En el legacy eran dos flujos superpuestos: Venta (menú) y Cotizar (asistencia) |
| **ColaboracionesYAuspicios** | **Sí activa:** auspicios, colaboraciones, influencers.<br>**No activa:** compras, promociones, reclamos. | Pide asistencia (en horario deriva, fuera de horario ticket). No pide que el cliente cuente su propuesta. | — · ⚠ motivo a confirmar | Antes enviaba una FAQ que pedía "coméntanos qué tienes en mente" |
| **SeguimientoPedido** *(ex PedidosPinflag)* | **Sí activa:** estado del pedido, cuándo llega. | Responde con el conocimiento de la web (link https://www.headchile.com/sigue-tu-pedido). Si hay integración de seguimiento, se evalúa activarla. | — | Antes respondía con una FAQ |
| **RetiroEnTienda** | **Sí activa:** retirar el pedido en tienda o sucursal.<br>**No activa:** envío a domicilio, ubicación de tiendas, cambios. | Responde con el conocimiento de la web (tiendas Head y puntos Blue Express). | — | Antes respondía con una FAQ |

⚠ **AsistenciaNotificacion ("Reconectar")**: en Gen 6 el pedido de hablar con una persona lo toma la derivación de la plataforma. Confirmar si "Reconectar" se sigue usando (por ejemplo, desde una plantilla de WhatsApp) antes de decidir si se migra.

## Lo que no se migra

| Elemento | Motivo |
| :-: | :-: |
| Flujos de búsqueda por categoría: Maleta23KG, ConsultaMochilaGenera, ConsultaMaletaGenerica, MochilasDeViaje, MochilasEjecutivas, MochilasOutdoor, MochilasUrbanas, MochilasInfantiles, MochilasPack | Los reemplazan la búsqueda y la recomendación de productos. La equivalencia "maleta de 23 kg = talla L" pasa a las instrucciones |
| QueTipoDeProducto | Estaba apagado y lo cubre la búsqueda de productos |
| NoDigas | Se elimina |
| MenúPrincipal y todos los menús | En Gen 6 no hay menús |
| FAQs | No se cargan en la primera etapa: el bot usa los conocimientos generados desde la web |
| Promociones vencidas | Todas vencieron (la última el 31/12/2025) |

## Derivación a humano y horarios

| Caso | Gen 6 |
| :-: | :-: |
| Cambio de producto | Asistencia · cambios · exchanges&returns |
| Falla o servicio técnico | Asistencia · techsupport · other |
| Ventas a empresas o cotizaciones de 30+ unidades | Asistencia · ⚠ sector y motivo a confirmar |
| Colaboraciones y auspicios | Asistencia · ⚠ motivo a confirmar |
| Pedido explícito de hablar con una persona | Derivación de la plataforma |
| El bot no tiene la información | Deriva (instrucciones) |
| Devoluciones, producto en mal estado, pedido incompleto, cobrado y rechazado, cancelar o modificar un pedido | ⚠ En el legacy no había flujo (las FAQs mandaban a "hablar con un humano"). Definir si se crean flujos de asistencia o si se resuelven con el conocimiento de la web y la derivación general |

**Regla para todos:** dentro de horario deriva en vivo; fuera de horario crea ticket. Ningún flujo crea un caso directo ni pide campos adicionales.

**Horario de asistencia del legacy:** lunes y martes 9:00–17:00, miércoles a viernes 9:00–16:00 (America/Santiago). ⚠ La FAQ de contacto informa lunes a jueves 08:30–18:00 y viernes 08:30–17:00. Hay que definir cuál se carga en la tienda 3819.

## Base de conocimientos

**Gen 6:** conocimientos generados desde https://www.headchile.com/. ⚠ Verificar que el conocimiento generado cubra los temas que hoy responden las FAQs: políticas de cambios y devoluciones (Reversso), devolución de dinero, garantía y servicio técnico, envíos (plazos, costos, couriers, sin fines de semana), retiro en tienda y Blue Express, seguimiento de pedido, medios de pago, cupones, boleta, tiendas físicas y ventas institucionales.

**Legacy (solo como referencia para validar los conocimientos):** 55 FAQs activas y sin keys; Conocimiento de 61 tiendas (`internal_branches`); 7 promociones vencidas.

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
- No pedir datos ni archivos más allá del contacto para derivar.
- ⚠ Tono e idioma a confirmar: tienda chilena (es_CL). El legacy mezclaba tuteo chileno y voseo argentino.
- No inventar precios, stock, plazos ni políticas que no estén en los conocimientos o en el catálogo.

## Hallazgos y puntos abiertos

**Del legacy**

- `flow:outOfHours` apuntaba a un flujo inexistente. No se migra.
- ServicioTecnico usaba el sector "tech support", que no existe (la key es `techsupport`). Se corrige en Gen 6.
- Venta y Cotizar se superponían. En Gen 6 se unen en VentasEmpresas.
- El nombre del flujo de seguimiento dice "Pinflag", pero las FAQs nombran 99 minutos, FEDEX y Blue Express, y la integración activa es Enviame.
- Las FAQs tenían contradicciones: el horario de contacto, la devolución de dinero (10 o 15 días) y dos links distintos de cambios. Hay que confirmar con el cliente qué dice la web hoy.

**Para Gen 6**

- ⚠ **Respuesta en un solo mensaje:** no hay un parámetro de config para forzarlo. Se cubre con instrucciones. Validar en QA y, si falla, reportarlo como brecha.
- ⚠ **Tienda 3819:** no tiene integraciones (Magento, Enviame, WhatsApp) ni horario de asistencia, y está cargada como AR sin zona horaria.
- ⚠ **Conocimientos desde la URL:** falta generarlos en la tienda 3819 y validar que cubran los temas de la tabla anterior.
- ⚠ Sector y motivo de VentasEmpresas y Colaboraciones.
- ⚠ Si se crean flujos de asistencia para devoluciones, producto en mal estado, pedido incompleto, cancelar o modificar un pedido.
- ⚠ Datos de contacto que se piden al derivar.

## Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 11/12/2026 | v1 | Migración | Creación del documento a partir del legacy (tienda 2581, bot 2526) | Relevamiento previo a la migración a Gen 6 | Tomas |
| 11/12/2026 | v2 | Migración | productSearch activado. Sin menús. Se quitan los flujos de búsqueda por categoría, NoDigas y QueTipoDeProducto. Ningún flujo pide campos adicionales. Cambios y ServicioTecnico pasan a asistencia (en horario deriva, fuera de horario ticket). Venta y Cotizar se unen. Base de conocimiento: conocimientos desde la web, sin FAQs en la primera etapa. Respuesta en un solo mensaje | Pedidos del cliente (costos de WhatsApp) y definiciones de Tomas | Tomas / cliente |
