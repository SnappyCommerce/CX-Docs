> Fuente: config legacy del bot "John L. Cook" (bot 3197, tienda **John L. Cook** 3304, team Wanama 2891) leída de la base de Snappy el 14/12/2026: `customJsonContexts` (JSON v2), menús del bot, FAQs (27 activas), Conocimientos (`internal_faqs`, `internal_branches`, `internal_promotions`), horario de asistencia, calendario, integraciones. Se suma la web pública, relevada el 14/12/2026 (home, /preguntas-frecuentes, /contacto, /locales/123 y /franquicias de shop.johnlcook.com.ar), y, como estructura destino, el aiEngineConfig Gen 6 de Wanama en producción (`aiEngineConfig_Wanama_Gen6_v4_prod`, igual al vigente en la tienda 3204).

**Snappy Commerce**

# Análisis Funcional — John L. Cook, Agente IA (legacy)

*John L. Cook Bot · Relevamiento del comportamiento vigente y definiciones para migrar a Gen 6 con el mismo comportamiento que Wanama*

## Cómo usar este documento

Este documento releva el comportamiento actual del bot legacy de John L. Cook (flujos, orquestador, menús, configuración global y base de conocimientos) y lo cruza con el comportamiento Gen 6 de Wanama, que es el que pidió replicar el cliente.

Sirve para validar con el cliente, detectar vacíos e inconsistencias y tener cada flujo documentado antes de armar el aiEngineConfig Gen 6.

**Criterio de documentación de flujos:** se documentan los flujos que ejecutan al menos una acción distinta de FAQ o menú.

**Estado en el orquestador:** el JSON tiene 4 flujos y **los 4 están habilitados en el orquestador**.

*Las notas marcadas con ⚠ señalan puntos a confirmar o brechas. Los hallazgos y pendientes se listan al final.*

## Datos de la tienda

| Dato | Legacy (tienda 3304) | Gen 6 de testeo |
| :-: | :-: | :-: |
| Nombre | John L. Cook | ⚠ No existe todavía. El team Wanama (2891) tiene solo Wanama (3204), Wanama Gen 6 (3750) y John L. Cook (3304) |
| Bot | "John L. Cook" (3197) | — |
| Web | https://shop.johnlcook.com.ar/ | — |
| Email | contacto@johnlcook.com (tienda). En la web: posventa@johnlcook.com.ar (cambios, devoluciones, Factura A, cripto y consultas generales) y transferencias@johnlcook.com (comprobantes) | — |
| WhatsApp con bot | +54 9 11 2859-8702 (confirmado por Tomas; es el de la web). La sección "Chateá con nosotros" de /contacto enlaza otro número (11 5041-6667) | — |
| País / zona horaria | AR · America/Argentina/Buenos_Aires | — |
| Idioma / moneda | es · es-AR · ARS | — |
| Canales con bot | Web y WhatsApp (sin canales botless) | — |
| Integraciones activas | micro-integrations, meta (página y catálogo), andreani, whatsapp | — |
| Plataforma e-commerce | ⚠ No figura en la base. La web carga recursos de POW (pow.la): confirmar | — |

## Sobre John L. Cook (según FAQs, Conocimientos y web)

- Marca de indumentaria femenina: jeans, remeras, buzos, camperas, vestidos y monos, faldas y shorts, camisas y accesorios (web).
- Comparte team con Wanama. Algunos locales de Wanama funcionan como "local amigo, solo pick-up" para John L. Cook.
- 23 locales publicados en la web (26 en el Conocimiento `internal_branches`, ver diferencias abajo). En 6 se puede retirar la compra online (Aguirre Outlet, Palmares, Paseo del Jockey, Patio Olmos, Pinamar, Remeros) y 2 son locales amigos de Wanama solo para pick-up (Devoto y Galerías Pacífico).
- Envíos a todo el país con Andreani (domicilio y sucursal, 3 a 10 días hábiles) y Saires a domicilio (72 h hábiles). Same Day solo en CABA para compras aprobadas antes de las 11:30. Retiro gratis en local: 5 días hábiles en CABA y GBA, 10 en el interior. Envío gratis desde $120.000.
- Pagos: crédito, débito, transferencia (BBVA), cupón de pago (Pago Fácil, Rapipago, Bapropagos, vigencia 3 días), saldo Mercado Pago, cripto por CoinPayments (4 h para pagar) y Oh! GiftCard.
- Cambios: 30 días corridos (online), por posventa@johnlcook.com.ar con asunto "Cambio + nº de pedido"; primer cambio gratis. Devoluciones: 10 días, asunto "Devolución + nº de pedido", sin reintegro del envío; reintegro por el mismo medio en ~72 h hábiles (7 a 10 días hábiles en el banco).
- No se modifican pedidos confirmados; la cancelación se pide por los canales de contacto.
- Contacto: WhatsApp +54 9 11 2859-8702, formulario /contacto/new. Atención (según la web) de lunes a viernes de 9 a 17; el horario que vale para el bot es el del calendario (ver Horario de asistencia). Newsletter o login: (011) 5606-5031. CV: rrhh@wanama.com. Mayoristas y franquicias: formulario en https://shop.johnlcook.com.ar/franquicias.
- El centro de ayuda cook.zendesk.com ya no existe (redirige a la página de Zendesk de centro cerrado).

# Requerimientos Funcionales

## Configuración Global

| Flujo nativo | Qué hace el flujo | Valor configurado |
| :-: | :-: | :-: |
| Versión de configuración | Versión del esquema de comportamiento. | v2 · personalidad `both`, idioma `argentino` |
| Saludo | Primer mensaje del bot. | Burbuja: "Hola! 👋 ¿Necesitas ayuda?" · En el chat: "Hola! Soy el asistente virtual de John L Cook. En que te podemos ayudar?" |
| Crear contacto | Datos que pide para crear un contacto. | ACTIVADO. email, firstName |
| Búsqueda de Producto (productSearch) | Búsqueda nativa en el catálogo. | Desde el menú principal (`action:productSearch`) |
| Promociones (promotions) | Informa promociones vigentes. | Desde el menú principal (`action:promotions:true`) ⚠ las 2 promociones cargadas no están vigentes (ver Conocimientos) |
| Sucursales (getBranches) | Lista sucursales. | Desde el menú principal (`action:getBranches`) |
| Carrito y checkout | Carrito desde el chat. | No figura en el JSON |
| Instrucciones del agente | Prompt general del bot. | ⚠ No figura en el JSON |
| Encuesta de satisfacción | Encuesta al cierre. | ⚠ No figura en el JSON |

## Menús

| Menú | Opciones y acción |
| :-: | :-: |
| **Menú principal** (cddf1cc1) — "En que te podemos ayudar hoy?" | 1. Asistencia para comprar ✨ → ⚠ sin acción<br>2. Buscar productos 🔍 → productSearch<br>3. Mi Pedido 📦 → ⚠ sin acción<br>4. Promociones 🔥 → promociones<br>5. Sucursales 📍 → sucursales |
| **Asistencia para comprar** (2de08c17) | 1. Medios de pago 💳 → ⚠ sin acción<br>2. Formas de envío 🚚 → ⚠ sin acción<br>3. Como comprar 🛒 → ⚠ sin acción<br>4. Ayuda para finalizar orden 💁🏼‍♂️ → **deriva a humano** |
| **Ayuda para finalizar orden** (db7e1333) | 1. No puedo finalizar mi compra ⚠️<br>2. Problema con medios de pago 🚫<br>3. Problema con envío ⛔<br>4. Confirmación de compra 👌<br>⚠ Todas sin acción |
| **Mi pedido** (7d1ca543) | 1. Estado de pedido 📦<br>2. Modificar mi dirección 🏠<br>3. Modificar mi pedido 🔄<br>4. Cancelar pedido ❌<br>5. Ya lo recibí ✅<br>⚠ Todas sin acción |
| **Problemas con mi compra** (f620dbb9) | 1. Me llegó incompleto/incorrecto ⚠️ → ⚠ sin acción<br>2. Quiero cambiar un producto 🔄 → ⚠ sin acción<br>3. Devolución ↩️ → ⚠ sin acción<br>4. Hablar con un asesor 🙍🏼 → **deriva a humano** |

⚠ 17 de las 22 opciones no tienen acción en la base: probablemente mandan el texto al orquestador. Además, ningún menú enlaza a los submenús: confirmar cómo se llega hoy a "Ayuda para finalizar orden", "Mi pedido" y "Problemas con mi compra".

## Flujos de Pre-Venta

| Flujo | Activadores | Comportamiento esperado |
| :-: | :-: | :-: |
| **MenuPrincipal** | **Sí activa:** saludos sin propósito ("hola", "buen día"), volver al menú.<br>**No activa:** saludo con un pedido concreto (cambio, reclamo, stock). | Muestra el menú principal. |
| **StockEnSucursal** | **Sí activa:** stock de un producto en una sucursal ("¿hay talle M de este jean en el local?", "quiero ir a probármelo").<br>**No activa:** cambios en un local, reclamos, saludos. | Deriva a asistencia. ⚠ Sin sector, sin motivo de ticket y sin campos. |

## Flujos de Post-Venta

| Flujo | Activadores | Comportamiento esperado |
| :-: | :-: | :-: |
| **CambiosYDevoluciones** | **Sí activa:** cambiar o devolver por gusto o talle ("me queda chico", "no me gustó").<br>**No activa:** producto roto, fallado o equivocado; stock en local; saludo. | 1) Sector **postsales**.<br>2) Asistencia con motivo **PostVenta** y campo adicional **Número de pedido** ("no confundir con el teléfono"). |
| **ReclamoPorProductoRecibido** | **Sí activa:** producto roto, en mal estado, manchado, con falla, descosido o equivocado (talle, color).<br>**No activa:** cambio voluntario, stock, saludo. | Igual que CambiosYDevoluciones: sector **postsales**, motivo **PostVenta**, campo **Número de pedido**. |

## Derivación a humano

| Caso | Cómo se deriva hoy | Sector · motivo |
| :-: | :-: | :-: |
| Cambio o devolución | Asistencia + número de pedido | postsales · PostVenta |
| Reclamo por producto recibido | Asistencia + número de pedido | postsales · PostVenta |
| Stock en sucursal | Asistencia | — · sin motivo |
| "Ayuda para finalizar orden" y "Hablar con un asesor" (menús) | transferToHuman | — |
| Pedido explícito de hablar con un humano (texto libre) | ⚠ Sin flujo | — |
| Factura que no llegó, cancelación, problemas para pagar | ⚠ Sin flujo. La FAQ de factura dice que el bot va a pedir email y número de pedido, pero una FAQ no deriva | — |

**Horario de asistencia:** la tienda tiene asignado el calendario **"Calendario" (id 11, compartido con el team Wanama, America/Buenos_Aires)**, que manda sobre el horario semanal de la tienda. **Definición (Tomas, 14/12/2026): el calendario de la tienda es la fuente de verdad del horario de atención.**

| Fuente | Horario |
| :-: | :-: |
| **Calendario 11 (fuente de verdad)** | Lunes a viernes 8:00–17:00 · sábado 9:00–12:00 · sin feriados cargados |
| Horario semanal de la tienda (ignorado mientras haya calendario) | Lunes a viernes 8:00–18:00 · sábado 9:00–18:00 |
| FAQ "¿Cuáles son los horarios de atención al cliente?" | Lunes a viernes 9:00–18:00 |
| Web (/contacto) | Lunes a viernes 9:00–17:00 |

El horario semanal de la tienda, la FAQ y la web no coinciden con el calendario. El cliente actualiza la FAQ de horario de atención con el horario del calendario: lunes a viernes de 8 a 17 y sábados de 9 a 12.

## Base de conocimientos

**FAQs:** 27 activas (FAQs v2, ninguna con key). Además hay 61 FAQs del esquema viejo (keys numéricas y PE1–PE6) habilitadas y sin mensaje: ⚠ confirmar si se usan.

| Tema | Datos que informa hoy |
| :-: | :-: |
| Compra online | Pasos de compra (⚠ la lista arranca en el paso 2), varios productos con un solo envío, crear cuenta, precios web y locales pueden diferir. |
| Medios de pago | Crédito, débito, efectivo (Pago Fácil, Rapipago, Bapropagos; no en eventos), transferencia, MercadoPago, cripto, Oh! GiftCard. Promos bancarias solo con la tarjeta del banco, no por MercadoPago. |
| Confirmación de compra | Tarjeta: mail en 24 h. Cupón de pago: hasta 72 h. Transferencia: comprobante a ⚠ transferencias@wanama.com. Otra FAQ dice "hasta 72 horas hábiles" para todos los casos. |
| Envíos | Todo el país. Costo y plazo según CP en el checkout. Same Day CABA y GBA comprando antes de las 11:30 (crédito, débito o dinero en cuenta); Next Day después de las 11, hasta 72 h. Entrega L–V 9 a 21. Andreani domicilio y sucursal: 3 a 10 días hábiles; 7 días para retirar en sucursal Andreani. Sin envíos al exterior. Demoras en eventos. |
| Envío gratis | Desde $120.000, no aplica con Oh! GiftCard. ⚠ La web dice $100.000 en la meta descripción y $120.000 en la barra. |
| Retiro en local | Gratis en locales habilitados, 10 días corridos para retirar, titular con tarjeta y DNI o tercero autorizado. 4 a 5 días hábiles en AMBA, 10 en el interior. |
| Seguimiento y recepción | Tracking por mail dentro de las 72 h. Recibe cualquier adulto con DNI. Si no hay nadie, 72 h para retirar en el centro de distribución (menciona Andreani o Webpack). |
| Modificar pedido | Sin pago: desde el carrito. Con pago y sin despachar: ⚠ la respuesta está cortada. No se agregan productos a pedidos confirmados. |
| Cambios y devoluciones | En local con el producto en perfecto estado y packaging. Online dentro de 30 días corridos por ⚠ atencionweb@wanama.com o WhatsApp. Misma prenda, otra prenda o cupón de crédito (6 meses). Primer cambio gratis. Reembolso con tarjeta en ~30 días. Cambio por falla: 10 a 15 días. |
| Pedido incorrecto o con falla | "Te vamos a tomar unos datos y un representante se comunicará". |
| Factura | Llega por mail al confirmar la compra. Si no llegó, "te voy a solicitar un email y el número de pedido". |
| Cupones | Códigos en mayúscula en el checkout. ⚠ Como el bot no informa cupones, el cliente desactiva esta FAQ ("¿Qué son los códigos o cupones promocionales?"). |
| Gift cards | Oh! GiftCard (link de compra, 180 días, una por compra online, no acumula promos; locales habilitados: Aguirre, Remeros, Pinamar, Cariló, Paseo del Jockey, Patio Olmos) y giftcards propias solo online. |
| Locales pick-up | Dos FAQs: **"LOCALES PARA PICKUP STORE WANAMA"** (9 locales de Wanama) y "LOCALES PARA PICKUP STORE - JOHN L. COOK" (5 locales). |
| Otros | Mayoristas: ⚠ link a https://www.wanama.com/franquicias. Empleo: "envianos un correo con tu CV" ⚠ sin mail. Horario de atención (ver contradicción arriba). |

**Conocimientos:**
- `internal_faqs`: copia indexada de las FAQs.
- `internal_branches`: 26 sucursales, 3 marcadas como "Wanama (Local amigo, solo pick-up)" (Galerías Pacífico, Devoto, Alto Rosario).
- `internal_promotions`: 2 promociones (ICBC y otros bancos 3 y 6 cuotas; 12 cuotas sobre $600.000 + 50% off). ⚠ Las dos tienen fecha de inicio igual a la de fin (21/03/2026 y 04/11/2026): no están vigentes.

## FAQs contra la web (14/12/2026)

Lo que la web publica hoy y difiere de las FAQs y Conocimientos cargados. Las FAQs las tiene que actualizar el cliente.

| Tema | FAQ / Conocimiento cargado | Web | Acción |
| :-: | :-: | :-: | :-: |
| Horario de atención | L–V 9 a 18 | L–V 9 a 17 | Cliente actualiza la FAQ con el horario del calendario (L–V 8 a 17, sáb 9 a 12), que es la fuente de verdad |
| Envío gratis | $120.000 (FAQ); "según mínimo de compra" (FAQ de envíos) | $120.000 (banner y Vigentes). La meta descripción dice $100.000 | Queda $120.000. La meta de la web la corrige el cliente |
| Same Day | CABA y GBA antes de las 11:30 + Next Day después de las 11 | Solo CABA, compras aprobadas antes de las 11:30. No hay Next Day | Cliente actualiza la FAQ de envíos |
| Transportes | Andreani (y "Webpack" en recepción) | Andreani y Saires a domicilio (72 h hábiles) | Cliente actualiza las FAQs de envíos y recepción |
| Retiro en local | 4 a 5 días hábiles en CABA y GBA | 5 días hábiles en CABA y GBA, 10 en el interior | Cliente actualiza la FAQ |
| Cambios | Online por atencionweb@wanama.com o WhatsApp | posventa@johnlcook.com.ar, asunto "Cambio + nº de pedido" | Cliente reemplaza el mail |
| Devoluciones | Mezcladas con cambios; reembolso en ~30 días | 10 días desde la recepción, asunto "Devolución + nº de pedido", sin reintegro del envío, fotos si se abrió, reintegro en ~72 h hábiles (7 a 10 días hábiles en el banco) | Cliente carga una FAQ de devoluciones |
| Transferencias | Comprobante a transferencias@wanama.com | transferencias@johnlcook.com (BBVA) | Cliente reemplaza el mail |
| Modificar pedido | Respuesta cortada | No se modifica un pedido confirmado; la cancelación se pide por los canales de contacto | Cliente completa la FAQ |
| Factura | "Te voy a solicitar un email y el número de pedido" | Factura A: enviar razón social, CUIT, dirección y nº de pedido a posventa@johnlcook.com.ar | Cliente reescribe la FAQ sin pedir datos y con el canal |
| Pedido incorrecto o con falla | "Te vamos a tomar unos datos" | posventa@johnlcook.com.ar | Cliente reescribe la FAQ sin pedir datos |
| Mayoristas | https://www.wanama.com/franquicias | https://shop.johnlcook.com.ar/franquicias (formulario) | Cliente reemplaza el link |
| Empleo | Sin mail | rrhh@wanama.com | Cliente agrega el mail |
| Medios de pago | Sin detalle de cripto, cupón ni banco | Transferencia BBVA, cupón con 3 días de vigencia, cripto por CoinPayments con 4 h para pagar | Cliente actualiza la FAQ |
| Promociones (Conocimiento) | 2 promociones no vigentes | 3 y 6 cuotas sin interés con Visa, Mastercard y Amex argentinas; 6 cuotas desde $200.000 y 12 desde $600.000 (Vigentes). La meta descripción dice 3 y 6 cuotas desde $190.000 | Cliente carga las promociones vigentes con fechas en Snappy |
| Locales (Conocimiento `internal_branches`) | 26 | 23 | Cliente actualiza el Conocimiento (ver abajo) |
| Locales pick-up (FAQ) | FAQ de John L. Cook con 5 locales + FAQ de locales de Wanama | 6 pick-up propios + 2 locales amigos de Wanama | Cliente reemplaza las dos FAQs por una con la lista de la web |

**Diferencias de locales (Conocimiento contra web):**
- Solo en el Conocimiento: Lomas de Zamora, Alto Rosario (local amigo Wanama) y Villa del Parque (pickup).
- Solo en la web: Aguirre Outlet (pick-up).
- Horarios que parecen distintos (verificar en la web): Adrogué (Conocimiento L–V 11 a 20 y S–D 11 a 21; web L–V 11 a 21) y Tortugas (Conocimiento L–D 10 a 22; web L–V 10 a 20).
- La FAQ de pick-up tiene horarios viejos de Galerías Pacífico (11 a 19) y Devoto (otro teléfono): la web y el Conocimiento coinciden (10 a 21, tel. 11-2325-8566).

## Diagramas de Flujo

*No aplica: la configuración vigente no tiene flujos con lógica condicional.*

## Requerimientos No Funcionales

*El JSON no incluye instrucciones del agente. La personalidad es `argentino`; las FAQs usan voseo con algunos errores de tildes ("Podes", "contas").*

# Definiciones para Gen 6 (mismo comportamiento que Wanama)

Base: `aiEngineConfig_Wanama_Gen6_v4_prod` (11 flow cards, igual al vigente en producción de Wanama). Se replica la estructura y se adapta el contenido a John L. Cook.

## Configuración global

| Ítem en Wanama Gen 6 | Qué se replica | Ajuste para John L. Cook |
| :-: | :-: | :-: |
| Prompt del sistema | Misma estructura (cómo responde, qué no hace, alcance) | Marca, web (shop.johnlcook.com.ar) y alcance de John L. Cook. Se sacan la regla de Wanama Kids y el cupón de bienvenida del alcance: el bot no informa cupones. Los locales amigos de Wanama (Devoto y Galerías Pacífico) se presentan como en la web: solo para retirar compras online |
| Dialecto, tono, emojis, objetivo | rioplatense · friendly · medium · both | Igual |
| Funnel | apparel · showAndAsk · sin oferta de carrito | Igual |
| Herramientas apagadas | Carrito, checkout, crear orden, factura, iniciar devolución, cancelar, stock por local, aviso de stock, listado de pedidos | Igual |
| Datos de contacto | Nombre, email y teléfono obligatorios para contacto, ticket y derivación | **Cambia** respecto del legacy (hoy pide email y nombre) |
| Asistencia | Contacto siempre · escala en horario · ticket fuera de horario · sector `support` · motivo `other` | Igual. Horario: el calendario de la tienda (L–V 8 a 17, sáb 9 a 12) |
| Promociones y sucursales | formattingPrompt de promos y sucursales, radio 20 km, sin productos sin stock | Igual. ⚠ Promociones sin vigentes hoy |
| Guardrail promotionClaim | Apagado | Igual |
| Fallback | "No tengo información sobre eso. Si querés, te pongo en contacto con una persona del equipo." | Igual |

## Flow cards

| Flow card Wanama | Tipo | Legacy John L. Cook | Estado para Gen 6 |
| :-: | :-: | :-: | :-: |
| cambiosYDevoluciones | Deriva (PostVenta) + n° de pedido + contacto | CambiosYDevoluciones | ✅ Se replica |
| reclamoProductoRecibido | Deriva (PostVenta) + n° de pedido + contacto | ReclamoPorProductoRecibido | ✅ Se replica |
| estadoCambioDevolucion | Deriva (PostVenta) + n° de pedido + contacto | No existe | ✅ Nuevo, no depende de datos del cliente |
| stockEnSucursal | Deriva (questionsBefore) + contacto | StockEnSucursal (sin motivo) | ✅ Se replica, suma motivo y contacto |
| factura | Deriva (billing) + contacto | No existe (solo FAQ) | ✅ Nuevo. ⚠ La FAQ de factura pide datos: el cliente la reescribe con el procedimiento de la web (Factura A por posventa@johnlcook.com.ar) |
| cuponDeBienvenida | Responde FAQ | No existe | ❌ No se migra (definición de Tomas: no se informa nada de cupones) |
| wanamaKids | Responde FAQ | No aplica | ❌ No se migra (es de Wanama) |
| modificarPedido | Responde FAQ | FAQ "¿Puedo modificar mi pedido?" (9462ea15) | ⚠ **Bloqueado hasta que el cliente complete la FAQ.** Según la web: un pedido confirmado no se modifica y la cancelación se pide por los canales de contacto |
| cancelarPedido | Deriva (cancelOrder) + contacto | No existe (opción de menú sin acción) | ✅ Nuevo. Coincide con la web (la cancelación se gestiona por contacto) |
| problemasParaComprar | Deriva (buyingIssues) + contacto | Menú "Ayuda para finalizar orden" | ✅ Nuevo como flow card |
| empleoCV | Responde FAQ | FAQ "¿Cómo puedo enviar una solicitud de empleo?" (f0291a0e) | ⚠ El cliente agrega a la FAQ el mail de la web: rrhh@wanama.com |

## Qué no se migra

| Legacy | Motivo |
| :-: | :-: |
| MenuPrincipal y los 5 menús | Wanama Gen 6 no usa menús. Su contenido queda cubierto por FAQs, flow cards y herramientas |
| 61 FAQs del esquema viejo (sin mensaje) | Sin contenido |

# Hallazgos y puntos abiertos

**Configuración**

- **No hay tienda Gen 6 de testeo** para John L. Cook: hay que crearla (y configurar integraciones, calendario y FAQs) antes de cargar el config.
- **Horario:** el calendario de la tienda es la fuente de verdad (L–V 8 a 17, sáb 9 a 12). La FAQ de horario la actualiza el cliente. El calendario es compartido con Wanama: si cambia, cambia para las dos marcas.
- **StockEnSucursal** deriva sin motivo de ticket.
- **Menús:** 17 opciones sin acción y submenús sin enlace desde el menú principal.
- **Sin flujo** para el pedido explícito de hablar con un humano, factura, cancelación o problemas para pagar.
- **Promociones:** las 2 cargadas no están vigentes.
- **Plataforma de e-commerce** no informada en la base (la web sugiere POW): confirmar que el catálogo y la consulta de pedidos funcionan por micro-integrations, como en Wanama.
- **WhatsApp:** el bot va en +54 9 11 2859-8702. La web también enlaza el 11 5041-6667 en "Chateá con nosotros".
- **Datos no incluidos:** instrucciones del agente y encuesta.

**FAQs (las corrige el cliente)**

- **Datos de Wanama en FAQs de John L. Cook:** la web confirma que son errores de copia. John L. Cook tiene sus propios canales: posventa@johnlcook.com.ar, transferencias@johnlcook.com y shop.johnlcook.com.ar/franquicias. La FAQ "LOCALES PARA PICKUP STORE WANAMA" sobra. El único dato de Wanama que publica la web es el mail de CV (rrhh@wanama.com).
- **FAQs que piden datos al cliente:** factura y pedido incorrecto o con falla. Se reescriben con el procedimiento de la web.
- **FAQs incompletas o desactualizadas:** ver la tabla "FAQs contra la web".
- **Falta FAQ:** devoluciones (plazo de 10 días).
- **Contradicciones que siguen abiertas:**
  - Confirmación de compra: 24 h con tarjeta y 72 h con cupón contra "hasta 72 horas hábiles" para todos (la web no lo aclara).
  - Cuotas: la web publica 6 cuotas desde $200.000 (Vigentes) y $190.000 (meta).
  - Locales habilitados para Oh! GiftCard (FAQ) no coinciden con la lista de pick-up de la web.

## Pendientes

**Para Tomas:**
1. **Plataforma:** ¿la tienda es POW? Hace falta para confirmar que catálogo y pedidos funcionan por micro-integrations.

**Para el cliente:**
- Cargar en Snappy las promociones vigentes con sus fechas (la web publica 3 y 6 cuotas sin interés, 6 cuotas desde $200.000 y 12 desde $600.000).
- Actualizar las FAQs y Conocimientos según la tabla "FAQs contra la web".

**Definiciones de Tomas (14/12/2026):**
- El horario de atención sale del calendario configurado en la tienda.
- El bot no informa nada de cupones y no lleva la flow card cuponDeBienvenida.
- El WhatsApp con bot es +54 9 11 2859-8702.

## Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 14/12/2026 | v1 | Migración | Creación del documento a partir del legacy (tienda 3304, bot 3197) y cruce con Wanama Gen 6 v4_prod. | Relevamiento previo a la migración a Gen 6 con el comportamiento de Wanama | Tomas |
| 14/12/2026 | v2 | Migración | Datos completados con la web (FAQs, contacto, locales, franquicias): mails propios de posventa y transferencias, horario web, envíos, devoluciones, cuotas, locales. Tabla de FAQs contra la web y pendientes para Tomas. | Completar la información faltante | Tomas |
| 14/12/2026 | v3 | Migración | Horario: el calendario de la tienda pasa a ser la fuente de verdad. Se sacan los cupones y la flow card cuponDeBienvenida. WhatsApp con bot: +54 9 11 2859-8702. | Definiciones de Tomas | Tomas |
