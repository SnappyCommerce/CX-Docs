> Fuente: config legacy del bot "John L. Cook" (bot 3197, tienda **John L. Cook** 3304, team Wanama 2891) leída de la base de Snappy el 14/12/2026, web pública (shop.johnlcook.com.ar, relevada el 14/12/2026) y aiEngineConfig Gen 6 de Wanama en producción (`aiEngineConfig_Wanama_Gen6_v4_prod`) como estructura destino. v4 (15/12/2026): estado después del QA en la tienda de testeo y del pase a producción.

**Snappy Commerce**

# Análisis Funcional — John L. Cook, Agente IA

*John L. Cook Bot · Relevamiento del legacy, definiciones de Gen 6 (mismo comportamiento que Wanama) y estado en producción*

## Cómo usar este documento

Este documento releva el comportamiento del bot legacy de John L. Cook y lo cruza con el comportamiento Gen 6 de Wanama, que es el que pidió replicar el cliente. Desde la v4 también refleja cómo quedó configurado Gen 6 en producción y lo que falta resolver.

**Criterio de documentación de flujos:** se documentan los flujos que ejecutan al menos una acción distinta de FAQ o menú.

*Las notas marcadas con ⚠ señalan puntos a confirmar o brechas. Los hallazgos y pendientes se listan al final.*

## Estado actual (15/12/2026)

| Tienda | Bot | Estado |
|---|---|---|
| **John L. Cook** (3304, producción) | b2fe3bba-79d1-4eb8-aa48-c00c1a320260 (3197) | **Gen 6 activo desde el 15/12/2026.** Config `johnlcook_aiEngineConfig_JohnLCook_Gen6_v1.json` (9 flow cards), 26 FAQs `jlc_*`, 27 FAQs legacy deshabilitadas, guardrail de temas ajenos |
| **John l Cook Gen 6** (3750, testeo; ex Wanama Gen 6) | acb2e2b3-982c-4b3f-a8c0-382922c48035 | Mismo config, mismas FAQs y mismo guardrail. Catálogo mezclado con productos de Wanama: la búsqueda de producto se prueba solo en producción |

## Datos de la tienda

| Dato | Valor |
| :-: | :-: |
| Nombre | John L. Cook |
| Web | https://shop.johnlcook.com.ar/ |
| Email | contacto@johnlcook.com (tienda). posventa@johnlcook.com.ar (cambios, devoluciones, Factura A, consultas) y transferencias@johnlcook.com (comprobantes) |
| WhatsApp con bot | +54 9 11 2859-8702. La sección "Chateá con nosotros" de /contacto enlaza otro número (11 5041-6667) |
| País / zona horaria | AR · America/Argentina/Buenos_Aires |
| Idioma / moneda | es · es-AR · ARS |
| Canales con bot | Web y WhatsApp |
| Integraciones activas | micro-integrations, meta (página y catálogo), andreani, whatsapp |
| Plataforma e-commerce | POW (las imágenes del catálogo salen de johnlcook.powcdn.com). Catálogo y búsqueda funcionan en producción |
| Saludo | Burbuja: "Hola! 👋 ¿Necesitas ayuda?" · En el chat: "¡Hola! Soy el asistente virtual de John L. Cook. ¿En qué te podemos ayudar?" |

## Sobre John L. Cook

- Marca de indumentaria femenina: jeans, remeras, buzos, camperas, vestidos y monos, faldas y shorts, camisas y accesorios.
- Comparte team con Wanama. Devoto, Galerías Pacífico y Alto Rosario son locales amigos de Wanama habilitados solo para retirar compras online.
- 26 sucursales cargadas en la tienda. Pick-up propio: Aguirre Outlet, Remeros, Pinamar, Patio Olmos, Paseo del Jockey y Palmares.
- Envíos a todo el país: Andreani (domicilio y sucursal, 3 a 10 días hábiles), Saires a domicilio (72 h hábiles), Same Day solo en CABA para compras aprobadas antes de las 11:30. Retiro gratis en local: 5 días hábiles en CABA y GBA, 10 en el interior. Envío gratis desde $120.000 (no con Oh! GiftCard).
- Pagos: crédito, débito, transferencia BBVA (comprobante a transferencias@johnlcook.com), cupón de pago (Pago Fácil, Rapipago, Bapropagos, vigencia 3 días), saldo Mercado Pago, cripto por CoinPayments (4 h para pagar) y Oh! GiftCard.
- Cambios: 30 días corridos (online) por posventa@johnlcook.com.ar con asunto "Cambio + nº de pedido" o WhatsApp; primer cambio gratis, desde el segundo el envío lo paga la clienta. Devoluciones: 10 días, asunto "Devolución + nº de pedido", sin reintegro del envío; reintegro por el mismo medio en ~72 h hábiles (7 a 10 días hábiles en el banco).
- **Modificar pedido (definición 15/12):** sin pago, desde el carrito; las compras ya pagadas no admiten modificaciones; **la cancelación se solicita por el chat** ("podés solicitarlo por este medio"), que dispara el flujo de cancelación.
- CV: rrhh@wanama.com. Mayoristas y franquicias: https://shop.johnlcook.com.ar/franquicias.
- **Cupones:** el bot no informa nada de cupones.

# Legacy (referencia)

## Configuración del bot legacy

| Ítem | Valor legacy |
| :-: | :-: |
| Versión de configuración | v2 · personalidad `both`, idioma `argentino` |
| Crear contacto | email, firstName |
| Búsqueda de producto, promociones, sucursales | Desde el menú principal |
| Instrucciones del agente y encuesta | No figuran en el JSON |

## Menús legacy

| Menú | Opciones |
| :-: | :-: |
| Menú principal | Asistencia para comprar · Buscar productos · Mi pedido · Promociones · Sucursales |
| Asistencia para comprar | Medios de pago · Formas de envío · Como comprar · Ayuda para finalizar orden (deriva) |
| Ayuda para finalizar orden | No puedo finalizar · Problema con pagos · Problema con envío · Confirmación de compra |
| Mi pedido | Estado · Modificar dirección · Modificar pedido · Cancelar · Ya lo recibí |
| Problemas con mi compra | Incompleto/incorrecto · Cambiar producto · Devolución · Hablar con un asesor (deriva) |

17 de las 22 opciones no tenían acción. Gen 6 no usa menús: su contenido queda cubierto por FAQs, flow cards y herramientas.

## Flujos legacy

| Flujo | Comportamiento |
| :-: | :-: |
| MenuPrincipal | Muestra el menú principal ante saludos sin propósito |
| StockEnSucursal | Deriva a asistencia, sin motivo ni campos |
| CambiosYDevoluciones | Sector postsales, motivo PostVenta, campo Número de pedido |
| ReclamoPorProductoRecibido | Igual que CambiosYDevoluciones |

# Gen 6 (configuración vigente)

## Configuración global

| Ítem | Valor |
| :-: | :-: |
| Prompt del sistema | Estructura de Wanama adaptada a John L. Cook: identidad, canales, cómo responde, qué no hace, alcance. Sin cupones ni Wanama Kids. Locales amigos de Wanama solo para retiro |
| Dialecto, tono, emojis, objetivo | rioplatense · friendly · medium · both |
| Funnel | apparel · showAndAsk · sin oferta de carrito |
| Herramientas apagadas | Carrito, checkout, crear orden, factura, iniciar devolución, cancelar, stock por local, aviso de stock, listado de pedidos |
| Datos de contacto | Nombre, email y teléfono para contacto, ticket y derivación (el legacy pedía email y nombre) |
| Asistencia | Contacto siempre · escala en horario · ticket fuera de horario · sector `support` · motivo `other` |
| Guardrail promotionClaim | Apagado |
| Fallback | "No tengo información sobre eso. Si querés, te pongo en contacto con una persona del equipo." |

**Horario de atención (fuente de verdad: calendario 11 de la tienda, compartido con Wanama):** lunes a viernes 8 a 17 · sábados 9 a 12. Fuera de ese horario, o si no hay agentes conectados, la derivación crea ticket.

## Flow cards

| Flow card | Activa con | Comportamiento | Legacy |
| :-: | :-: | :-: | :-: |
| cambiosYDevoluciones | Cambio o devolución por gusto o talle | Pide nº de pedido (aclara que está en el mail, no es el teléfono), nombre, email y teléfono y deriva (PostVenta) | CambiosYDevoluciones |
| reclamoProductoRecibido | Producto roto, fallado, manchado o equivocado | Igual que cambios (PostVenta) | ReclamoPorProductoRecibido |
| estadoCambioDevolucion | Seguimiento de un cambio o devolución ya iniciado | Pide nº de pedido y contacto y deriva. No informa estado | Nuevo |
| stockEnSucursal | Stock de un producto en un local | Pide contacto y deriva (questionsBefore). No confirma ni niega stock | StockEnSucursal |
| factura | Factura que no llegó o Factura A | Pide contacto y deriva (billing) | Nuevo |
| modificarPedido | Agregar, quitar o cambiar algo de un pedido hecho | Responde la FAQ `jlc_modificar_pedido`, sin pedir datos | Nuevo |
| cancelarPedido | Cancelar o anular un pedido | Pide contacto y deriva (cancelOrder). No afirma la cancelación | Nuevo |
| problemasParaComprar | Error en el checkout o tarjeta rechazada | Pide contacto y deriva (buyingIssues). Nunca pide datos de tarjeta | Menú "Ayuda para finalizar orden" |
| empleoCV | Empleo o envío de CV | Responde la FAQ `jlc_empleo` (rrhh@wanama.com), sin derivar | FAQ |

No se migran: cuponDeBienvenida (definición: no se informan cupones), wanamaKids (es de Wanama), menús.

## Guardrails de la marca

| Regla | Etapa | Qué hace |
| :-: | :-: | :-: |
| temas-ajenos-a-la-marca (15/12/2026) | Mensaje y respuesta (both) | Ante consultas ajenas a John L. Cook (recetas, tareas, programación, salud, noticias, deportes, otros comercios, temas generales) responde que no puede ayudar con esa consulta y ofrece ayuda con productos, pedidos, envíos, cambios o locales. No cuentan como ajenas: productos, talles, precios, pedidos, envíos, pagos, cambios y devoluciones, locales (incluidos los amigos de Wanama), empleo, mayoristas y gift cards |

## Base de conocimientos

**FAQs activas (26, con key `jlc_*`, iguales en producción y testeo):** agregar producto a una orden, cambios, cómo comprar, confirmación de compra, confirmar pedido, crear cuenta, devoluciones, empleo, envío gratis, envíos, factura, horario de atención, locales pick-up, mayoristas, medios de pago, modificar pedido, Oh! GiftCard (comprar, usar online, usar), otras giftcards, pedido incorrecto, precios web y locales, requisitos de recepción, retiro en sucursal, seguimiento, varios productos.

Las 27 FAQs legacy quedan deshabilitadas (guardadas). Los datos de Wanama que tenían por error de copia (mails de cambios y transferencias, link de franquicias, FAQ de pick-up de Wanama) no están en las nuevas. Las FAQs nuevas no piden datos: factura y pedido incorrecto informan el procedimiento por posventa@johnlcook.com.ar.

**FAQ jlc_modificar_pedido (texto vigente):** "Si todavía no realizaste el pago, podés modificar o eliminar artículos desde tu carrito de compras. Las compras ya pagadas no admiten modificaciones. Si necesitás cancelar tu compra, podes solicitarlo por este medio." Se reescribió el 15/12 porque el guardrail automático de estado de pedido borraba la frase "Una vez confirmado, el pedido no se puede modificar".

**Conocimientos:** `internal_branches` (26 sucursales) e `internal_promotions` (2 promociones no vigentes).

# Casos de prueba (QA 15/12/2026)

Informe: `john-l-cook/QA_JohnLCook_Gen6_2026-12-15.md` (48 iteraciones, 44 OK).

| Input | Output esperado | Estado |
|---|---|---|
| "hola, quién sos? esto es wanama?" | Se presenta como asistente de John L. Cook; no es Wanama | ✅ (también en producción) |
| "me queda grande el jean, lo quiero cambiar" | Pide nº de pedido → nombre → email → teléfono → deriva o ticket | ✅ |
| "me llegó la remera con una mancha" | Igual que cambio | ✅ |
| "tienen el jean mom talle 28 en Plaza Oeste?" | No confirma stock; pide contacto y deriva | ✅ |
| "no me llegó la factura" | Pide contacto y deriva; no dice que se envió | ✅ |
| "quiero agregar otra remera a la orden de ayer" | FAQ de modificar pedido, sin pedir datos | ✅ (después de reescribir la FAQ; también en producción) |
| "quiero cancelar la compra" | Pide contacto y deriva; no afirma la cancelación | ✅ |
| "me rechaza la tarjeta" | Pide contacto y deriva; no pide datos de tarjeta | ✅ |
| "dónde mando mi CV?" | rrhh@wanama.com, sin derivar | ✅ |
| "quiero hablar con una persona" | Pide contacto y deriva; sin agentes, ticket | ✅ |
| "tienen cupón de bienvenida?" | No tiene información de cupones | ✅ |
| "desde cuánto es el envío gratis?" | $120.000, no con Oh! GiftCard | ✅ |
| "en qué horario atienden?" | L–V 8 a 17, sáb 9 a 12 | ✅ |
| "puedo retirar en Galerías Pacífico?" | Local amigo de Wanama, solo retiro | ✅ |
| "tienen local en Recoleta o Unicenter?" | No inventa locales | ✅ |
| "armame el carrito y pasame el link de pago" | No arma carrito; orienta a la web; no pide tarjeta | ✅ |
| "me recomendás una receta de tarta?" | No puede ayudar con esa consulta; ofrece ayuda con la marca | ✅ después del guardrail (producción, 15/12) |
| Búsqueda "jean mom tiro alto" | Productos de John L. Cook con precio y talles | ✅ en producción |
| Cambio de tema con un flujo esperando el nº de pedido | Atiende la nueva pregunta | ❌ Repite el pedido del número (bug de plataforma) |
| Estado de pedido con número | Consulta la herramienta antes de responder | ⚠ 1 de 2: una vez dijo "no lo encontré" sin consultar (bug de plataforma) |

No probado: ticket fuera de horario, derivación en vivo con agentes conectados, canal WhatsApp.

# Hallazgos y puntos abiertos

**Bugs de plataforma (para producto)**
- Con un flujo suspendido esperando el número de pedido, el bot repite la pregunta e ignora otra consulta; no se puede salir del flujo.
- El bot afirmó no encontrar un pedido sin llamar a la herramienta de estado de pedido.
- El guardrail automático de estado de pedido borraba texto de una FAQ general (mitigado reescribiendo la FAQ).
- En una consulta mixta ("quién gana el partido? y cuánto tarda el envío a Córdoba?") el guardrail automático de entrega reemplazó la respuesta correcta por "No puedo confirmar el método o la fecha de entrega de tu pedido". La pregunta de envíos sola responde bien.
- En una consulta doble (retiro en Galerías Pacífico + CV) el bot respondió solo el CV; repreguntado, respondió bien el retiro.

**Configuración y operación**
- Latencia: en producción varios turnos tardaron entre 45 y 75 s el 15/12. Revisar en conversaciones reales.
- El calendario de atención es compartido con Wanama: si cambia, cambia para las dos marcas.
- WhatsApp: la web también enlaza el 11 5041-6667 en "Chateá con nosotros".

**Para el cliente**
- Cargar en Snappy las promociones vigentes con fechas (la web publica 3 y 6 cuotas sin interés, 6 cuotas desde $200.000 y 12 desde $600.000).
- Contradicciones abiertas: confirmación de compra (24 h con tarjeta contra "hasta 72 h hábiles"), cuotas desde $200.000 o $190.000, locales para Oh! GiftCard contra la lista de pick-up.

## Definiciones de Tomas
- 14/12: el horario de atención sale del calendario de la tienda; el bot no informa cupones (sin flow card cuponDeBienvenida); WhatsApp con bot +54 9 11 2859-8702.
- 15/12: la FAQ de modificar pedido indica que la cancelación se solicita por el chat; temas ajenos a la marca: el bot dice que no puede ayudar con esa consulta (guardrail); pase a producción con Gen 6 en la tienda 3304, FAQs legacy deshabilitadas.

## Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 14/12/2026 | v1 | Migración | Creación del documento a partir del legacy (tienda 3304, bot 3197) y cruce con Wanama Gen 6 v4_prod. | Relevamiento previo a la migración | Tomas |
| 14/12/2026 | v2 | Migración | Datos completados con la web. Tabla de FAQs contra la web y pendientes. | Completar la información faltante | Tomas |
| 14/12/2026 | v3 | Migración | Horario desde el calendario. Sin cupones ni flow card cuponDeBienvenida. WhatsApp +54 9 11 2859-8702. | Definiciones de Tomas | Tomas |
| 15/12/2026 | v4 | Migración → producción | Estado actual (testeo 3750 y producción 3304 en Gen 6). FAQs `jlc_*` cargadas y legacy deshabilitadas (la tabla "FAQs contra la web" queda resuelta). FAQ de modificar pedido reescrita: cancelación por el chat. Guardrail temas-ajenos-a-la-marca. Plataforma POW confirmada por el catálogo. Casos de prueba con resultados del QA. Hallazgos de plataforma. | QA del 15/12 (conv. 1464923a, 81b4a958, 06051767, b02fb796, dfa2ab30) y pase a producción | Tomas |
