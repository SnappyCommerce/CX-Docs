> Fuente: config legacy del bot "Tami" (bot 3059, tienda **Tramontina** 3164, team Tramontina 2787), leída el 16/12/2026. El JSON v2 (`customJsonContexts`) y la config del bot y la tienda salen del MCP de Snappysama (`mcp_get_bot`). Del MCP de Snappy salen las FAQs (36, en vista previa: las respuestas largas vienen cortadas), los Conocimientos, el horario de atención, las integraciones y las sucursales. **Grafana sigue con 504**: el contenido del menú principal queda pendiente.

**Snappy Commerce**

# Análisis Funcional — Tramontina, Agente IA (legacy)

*Bot Tami · Relevamiento del comportamiento vigente y definiciones para migrar a Gen 6 (sin bot de referencia)*

## Cómo usar este documento

Este documento releva el comportamiento actual del bot legacy de Tramontina (flujos, orquestador, configuración global y base de conocimientos) y define qué se replica, qué cambia y qué no tiene equivalente en Gen 6.

**Criterio de documentación de flujos:** se documentan todos los flujos del JSON, porque la mayoría son de solo FAQ con nombre propio en el orquestador (sirven de activadores en Gen 6).

**Estado en el orquestador:** el JSON tiene **19 flujos** y **20 funciones en el orquestador**: 16 encendidas y 4 apagadas (`seguimiento`, `CyberWeek`, `CyberWeekCuotasYEnvios` y `CyberWeekEstadoDePedido`). `Sucursales` está **duplicada** (dos funciones con el mismo nombre y descripciones distintas). No hay funciones por defecto (`default-N`).

*Las notas marcadas con ⚠ señalan puntos a confirmar o brechas. Los hallazgos y pendientes se listan al final.*

## Datos de la tienda

| Dato | Legacy (tienda 3164) | Gen 6 |
| :-: | :-: | :-: |
| Nombre | Tramontina | **Tramontina (Gen 6)** (3824), creada el 16/12/2026 en el mismo team |
| Bot | Tami (3059), activo | Tami (3715), apagado, `aiEngineConfig` sin cargar (revisión 0) |
| Web | https://www.tramontina.com.ar/ | Igual |
| Email de la tienda | info@tramontina.com.ar | Igual |
| País / zona horaria | AR · America/Argentina/Buenos_Aires | ⚠ Zona horaria vacía |
| Idioma / moneda | es · es-AR · ARS | Igual |
| Canales con bot | Web y WhatsApp (`displayChannels`). Mercado Libre botless y deshabilitado en el JSON | ⚠ `displayChannels` vacío |
| Integraciones activas | **VTEX**, **Envio Pack**, **Mercado Libre**, **WhatsApp**, **Mails** (cuenta 1555). Apagadas, entre otras: VTEX IO, Mercado Pago, OpenAI | ⚠ Cuenta 1928: **ninguna integración activa** |
| Sucursales | 0 cargadas (no tiene local físico) | — |
| Horario de atención | L–V 8:00–17:00 (horario semanal, sin calendario). Sáb y dom sin atención | Sin calendario ni horario |
| Saludo | Burbuja: "Hola! 👋" (`greetingBubble` 0) · En el chat: vacío · `mainMenuGreeting` activo (menú 7b3771f7) | "Hola! 👋" · sin menú |
| Calificación de FAQs | Activa | Activa |
| CSAT automático del agente | Al finalizar: sí. Al abandonar y al transferir: no | Al abandonar: sí. Al finalizar y transferir: no (⚠ invertido respecto del legacy) |
| Debounce de mensajes | 5 s | 5 s |

⚠ La tienda 3824 trae en `customJsonContexts` un template genérico en inglés (`orderCancelation`, `exchange`, `modifyOrder`, `wholeSale`, `orderReturn`, `purchaseIssue`). No sale del legacy de Tramontina y Gen 6 no lo usa (corre con el `aiEngineConfig`): no se toma como requerimiento.

## Sobre Tramontina (según FAQs y JSON)

- Marca de artículos de cocina, comedor y herramientas: baterías de cocina (líneas **Solar** y **Allegra**, acero inoxidable de fondo triple), cubiertos de acero, termos, bordeadoras. Vende también electrodomésticos, muebles y bachas (excluidos de envío gratis y de 18 cuotas). Tiene FAQ de servicio técnico de **BGH** (microondas y hornos eléctricos).
- **Sin local físico** ni retiro en sucursal: solo venta online con envío a domicilio a todo el país (sin retiro en sucursal del correo).
- **Pagos:** tarjetas de débito y crédito adheridas a Mercado Pago. **12 cuotas sin interés** en todo el sitio y **18 cuotas sin interés** en compras de más de $250.000 (no aplica a electrodomésticos).
- **Envíos:** plazo según código postal (se calcula en el producto o en el checkout). **Envío gratis** en compras de más de $200.000 (no incluye electrodomésticos, muebles ni bachas). El repartidor pide DNI y firma.
- **Pedido:** confirmación por mail al acreditarse el pago (hasta 72 h hábiles); número de seguimiento por mail dentro de las 72 h desde la confirmación. No se pueden agregar ni modificar productos de un pedido ya hecho (hay que hacer una compra nueva).
- **Cancelación:** desde la web, registrándose y eligiendo el motivo (⚠ respuesta cortada: falta el plazo).
- **Cambios y devoluciones:** producto sin uso, con embalaje en perfectas condiciones y manuales (⚠ respuesta cortada: falta el procedimiento).
- **Factura:** llega por mail como adjunto. **Factura A:** sí; después de la compra se indica número de pedido, CUIT y razón social, se emite B y luego se modifica a A.
- **Servicio técnico:** Tramontina no tiene servicio técnico propio (reclamos a info@tramontina.com.ar). Bordeadoras: teléfonos del servicio técnico por zona. BGH: 0810-222-1244 (L–V 8 a 18) y hogar@bgh.com.ar. No venden repuestos.
- **Mayorista:** desde 50 unidades (según el JSON). CV a info@tramontina.com.ar. Cupones: por registro en la web y redes sociales.

# Requerimientos Funcionales (legacy)

## Configuración Global

| Ítem | Qué hace | Valor legacy |
| :-: | :-: | :-: |
| Versión de configuración | Esquema de comportamiento | v2 · rol `both`. Sin idioma, emoji ni país en el JSON (toma los defaults) |
| Crear contacto | Datos para crear el contacto | `email`, `firstName` y `phone` obligatorios |
| Generar checkout | Link de pago desde el chat | Habilitado (VTEX). Pide nombre, email y teléfono |
| Búsqueda de productos | Búsqueda nativa | Habilitada (VTEX), con `includeProductCharacteristicsInQuery` |
| Estado de pedido | Consulta nativa (`orderTracking`) | Encendida. `userIdPrompt` vacío (pide el dato por defecto) |
| Factura del pedido | `orderInvoice` | Apagada |
| Stock por sucursal | `productBranches` | Apagada (no hay sucursales) |
| Asistencia humana | `humanAssistance` | Sin acciones configuradas (no hay mensajes con acción directa) |
| Ticket | `createTicket` | No figura: sin aviso de fuera de horario ni mensaje de error propios |
| Contextos | Etiquetas del bot | Ninguno |
| Menús | Menú principal | Menú 7b3771f7 (saludo sin contexto y "volver al menú"). ⚠ Contenido pendiente (Grafana) |
| Instrucciones del agente | Prompt general | No figuran en el JSON |

## Horario de atención

| Fuente | Horario |
| :-: | :-: |
| Horario de asistencia de la tienda (vigente, sin calendario) | Lunes a viernes 8:00–17:00 · sábado y domingo sin atención |
| FAQ "¿Cuáles son los horarios de atención al cliente?" | Lunes a viernes de 8 a 17 hs (coincide) |

⚠ Sin calendario: no hay feriados cargados. El JSON no tiene aviso de ticket fuera de horario.

## Flujos de Pre-Venta

| Flujo | Activadores (del orquestador) | Comportamiento legacy |
| :-: | :-: | :-: |
| **Cuotas** | **Sí:** cuotas, cuotas sin interés, promociones bancarias.<br>**No:** — | FAQ "Cuotas Sin Interes?": 12 cuotas en todo el sitio, 18 en compras de más de $250.000 (no electro) |
| **Envios** | **Sí:** a qué provincia envían, envíos, Tierra del Fuego.<br>**No:** — | FAQ "¿Realizan envíos?" (todo el país, sin retiro en correo) + FAQ "Envio Gratis?" (más de $200.000, sin electro, muebles ni bachas). No incluye la FAQ de plazos ("¿Cuanto demoran los envios?") |
| **Sucursales** (×2) | **Sí:** sucursales, tienda, showroom, locales, ¿tienen local?, puntos de venta, ¿dónde están ubicados?<br>**No:** — | FAQ "Local físico o sucursales?": no hay local físico, envíos a todo el país. ⚠ Función duplicada en el orquestador |
| **LineaSolarYAllegra** | **Sí:** diferencia entre la línea Solar y Allegra, batería de cocina Solar, batería de cocina Allegra.<br>**No:** — | FAQ de comparación de líneas. ⚠ "Batería de cocina Solar/Allegra" sola puede ser una búsqueda de producto, no una comparación |
| **Mayorista** | **Sí:** venden por mayor, mayorista, revendedor, compra de 50 unidades o más ("quiero comprar 50 cuchillos").<br>**No:** — | Sector `mayorista` ⚠ (a verificar que exista), **ticket** `wholeSale` con **Razón social, CUIT, Ubicación (localidad y provincia) y Productos**, y después **asistencia** `wholeSale` (ticket + derivación). No hay FAQ mayorista |
| **ConsultaFacturaA** | **Sí:** ¿hacen / emiten / trabajan con factura A?, ¿dan A o solo B?<br>**No:** quiero factura A, cambiar B por A | FAQ "Hacen factura A?": sí, con número de pedido, CUIT y razón social; se emite B y se modifica a A. ⚠ Los negativos apuntan a `SolicitarFacturaA`, que no existe (el flujo es `GestionFacturaA`) |
| **MenuPrincipal** | **Sí:** volver al menú principal, saludo sin contexto | Muestra el menú 7b3771f7 |

## Flujos de Post-Venta

| Flujo | Activadores (del orquestador) | Comportamiento legacy |
| :-: | :-: | :-: |
| **GestionFacturaA** | **Sí:** quiero / necesito factura A, cambiar mi factura B por A.<br>**No:** consultas informativas sobre factura A | Asistencia con motivo `billing`, pide **CUIT** y **Razón social**. Sin sector. ⚠ **No pide número de pedido**, que la FAQ de Factura A pide |
| **PedidoNoEntregado** | **Sí:** no cumplieron la fecha pactada, no llegó, no encuentran mi dirección, imposible de entrega.<br>**No:** estado del pedido, "aún no llegó mi pedido" | Asistencia con motivo `after`, pide **Datos de la dirección** (calle, altura, piso/depto, CP, localidad, teléfono, provincia, observaciones, link de Google Maps). Sin sector. No pide número de pedido. ⚠ "No llegó" (sí) y "aún no llegó mi pedido" (no) son casi iguales |
| **CambiosyDevoluciones** | **Sí:** cambios, devolución, arrepentimiento de compra.<br>**No:** — | Sector `postsales`, **ticket** `after` ("Cambios y devoluciones", sin campos) y después **asistencia** `after` (ticket + derivación). **No informa la política**, aunque existe la FAQ "¿Cómo realizo un cambio o devolución?" |
| **CancelacionPedido** | **Sí:** cancelar mi pedido o compra, me arrepentí y quiero cancelar, dar de baja mi pedido.<br>**No:** devolver o cambiar algo recibido, no llegó, estado del pedido, producto roto, factura | FAQ "Como cancelar un pedido?" (desde la web, registrado, eligiendo el motivo). **No deriva**. ⚠ "Me arrepentí" compite con "arrepentimiento de compra" de CambiosyDevoluciones; la FAQ también cubre el botón de arrepentimiento |
| **ReclamoProducto** | **Sí:** reclamo de producto, falla de producto, rotura, falla de materia prima o fábrica.<br>**No:** servicio técnico de bordeadoras | FAQ "Como hago un reclamo por mi producto?": no hay servicio técnico, escribir a info@tramontina.com.ar. **No deriva**. ⚠ "Rotura" se pisa con "llegó dañado" (FAQ de pedido incorrecto) |
| **ServicioTécnicoBordeadoras** | **Sí:** garantía o servicio técnico de bordeadoras, se me rompió la bordeadora, repuestos de bordeadora, carretel, asa, tanza.<br>**No:** — | FAQ con los teléfonos del servicio técnico de bordeadoras, la misma para cualquier localidad o provincia |
| **RepuestosDeProductos** | **Sí:** repuesto, repuesto de producto, de termo, de tapa.<br>**No:** — | FAQ "Repuestos de un producto": no venden repuestos. ⚠ Dice "dejamos asentada su consulta" sin ninguna acción detrás. ⚠ "Repuesto" compite con "repuesto de bordeadoras" |

## Otros flujos

| Flujo | Estado | Comportamiento legacy |
| :-: | :-: | :-: |
| **seguimiento** | Apagado en el orquestador | `notify`: "Hacele seguimiento al cliente… Si la conversación es de venta ofrecele asistencia humana". ⚠ Confirmar si lo dispara una automatización |
| **SeguimientoCSAT** | Encendido, **sin descripción** | Encuesta (`survey`). ⚠ Encendido sin descripción: no tiene activadores definidos para el orquestador |
| **CyberWeek** · **CyberWeekCuotasYEnvios** · **CyberWeekEstadoDePedido** | Apagados | FAQs de evento, también deshabilitadas. Estacionales: **no se migran** |

## Derivación a humano

| Caso | Cómo se deriva hoy | Sector · motivo |
| :-: | :-: | :-: |
| Hablar con una persona | Asistencia nativa (sin flujo propio) | Defaults de plataforma |
| Gestión de factura A | Asistencia con CUIT y razón social | — · billing |
| Pedido no entregado | Asistencia con datos de dirección | — · after |
| Cambios y devoluciones | **Ticket** + asistencia | postsales · after |
| Mayorista | **Ticket** con razón social, CUIT, ubicación y productos + asistencia | ⚠ mayorista · wholeSale |

No derivan: reclamo de producto, cancelación, servicio técnico (bordeadoras y BGH), repuestos y **pedido incorrecto o incompleto** (esa FAQ dice "te voy a tomar unos datos y un representante se comunicará", pero no hay flujo que lo haga).

## Base de conocimientos

**FAQs:** 36 (30 habilitadas, 6 deshabilitadas, todas de Cyber). Ninguna tiene key. Ya están copiadas en la tienda Gen 6 (3824), con otros IDs.

| Tema | Datos que informa hoy |
| :-: | :-: |
| Compra online | Cómo comprar, crear cuenta, cupones (registro y redes), cambio de precios, producto fuera de catálogo |
| Medios de pago y cuotas | Débito y crédito por Mercado Pago. 12 y 18 cuotas sin interés (ver "Sobre Tramontina") |
| Envíos | Todo el país, sin retiro en correo. Plazo por CP. Envío gratis desde $200.000. Requisitos de recepción (DNI y firma) |
| Locales | Sin local físico (dos FAQs casi iguales) y sin retiro en sucursal |
| Pedido | Confirmación por mail (72 h hábiles), número de seguimiento (72 h), no se puede agregar ni modificar, cancelación desde la web |
| Postventa | Cambios y devoluciones (condiciones), pedido incorrecto o incompleto, reclamo de producto (info@), repuestos (no venden) |
| Factura | Factura por mail. Factura A con número de pedido, CUIT y razón social |
| Servicio técnico | Bordeadoras (teléfonos), BGH (0810 y mail) |
| Productos | Solar vs Allegra, juegos de cubiertos, cuidado de ollas |
| Otros | Horario de atención (L–V 8 a 17), CV |
| Cyber (deshabilitadas) | Cyber Week, Cyber Monday, cuotas y envíos en Cyber, dónde está mi pedido en Cyber |

**Conocimientos:** 1, "Cyber Monday" (promos, cuotas y envío gratis del evento), con vigencia del 01/11 al 30/11/2026: **vencido**.

## Requerimientos No Funcionales

*El JSON no incluye instrucciones del agente ni idioma, emoji o país. La personalidad es `both` en español. Las FAQs usan voseo y emojis en el título.*

# Definiciones para Gen 6

Sin bot de referencia: se replica el comportamiento del legacy con las convenciones Gen 6 (cards con nombre y descripción claros, sectores y motivos del catálogo global, herramientas nativas).

## Configuración global

| Ítem legacy | Gen 6 | Nota |
| :-: | :-: | :-: |
| Rol `both` | Objetivo `both` | Igual |
| Contacto: nombre, email y teléfono | Datos de contacto obligatorios para contacto, ticket y derivación | Igual |
| Búsqueda de productos + generar checkout (VTEX) | Búsqueda de catálogo + carrito/checkout VTEX | ⚠ Activar VTEX en la cuenta 1928 |
| `orderTracking` encendido | Estado de pedido nativo (VTEX) | **Cambia:** Gen 6 busca por número de pedido o por email/teléfono |
| `orderInvoice` y `productBranches` apagados | Herramientas de factura y stock por sucursal apagadas | Igual (no hay sucursales) |
| Horario L–V 8–17 | Mismo horario en la tienda 3824 (calendario u horario semanal) | ⚠ Hoy la 3824 no tiene horario |
| Menú principal | Sin equivalente | ⚠ No hay menús en Gen 6. Definir si el saludo nombra los temas del menú (necesito su contenido) |
| `seguimiento` · `SeguimientoCSAT` | Fuera del JSON | Automatizaciones de la plataforma (tarea del CX owner) |
| Mercado Libre botless | Fuera del JSON | Configurar el canal en la tienda 3824 |
| Guardrail promotionClaim | Apagado | Criterio para todos los Gen 6 |

## Flujos: legacy → Gen 6

| Flujo legacy | Gen 6 | Qué cambia |
| :-: | :-: | :-: |
| ServicioTécnicoBordeadoras | Card que responde con su FAQ | Negativos: BGH, repuestos de termo o tapa, reclamos de otros productos |
| — (FAQ suelta de BGH) | Card que responde con la FAQ de BGH | ⚠ Nuevo: para que microondas y hornos no caigan en ReclamoProducto |
| RepuestosDeProductos | Card que responde con su FAQ | Negativos: bordeadoras (carretel, asa, tanza) |
| ReclamoProducto | Card que responde con su FAQ (info@) | Igual (no deriva). Negativos: bordeadoras, BGH, llegó dañado o incompleto, cambio o devolución sin falla. ⚠ Confirmar si debería derivar |
| — (FAQ de pedido incorrecto o incompleto) | Card con número de pedido + derivación | ⚠ Nuevo. Sector `afterSales`. Cubre incorrecto, incompleto y llegó dañado. La FAQ promete que un representante contacta y el legacy no lo hace |
| LineaSolarYAllegra | Card que responde con su FAQ | Activadores solo de **comparación** entre líneas; "batería Solar" sola va a la búsqueda de producto |
| ConsultaFacturaA | Card que responde con su FAQ | Se corrige el negativo a `GestionFacturaA` |
| GestionFacturaA | Card con **número de pedido**, CUIT y razón social + derivación | Sector `administration` · motivo `billing`. **Cambia:** suma el número de pedido que pide la FAQ |
| PedidoNoEntregado | Card con datos de dirección + derivación | Sector `afterSales` · motivo `after`. ⚠ Definir si pide número de pedido. Se separa de "¿dónde está mi pedido?" (estado nativo) |
| CambiosyDevoluciones | Card con la FAQ de cambios y devoluciones + derivación | Sector `afterSales` · motivo `returns`. **Cambia:** informa la política antes de derivar y queda solo derivación (el legacy hacía ticket + asistencia) |
| CancelacionPedido | Card que responde con su FAQ | Igual (no deriva). Herramienta de cancelar pedido apagada. "Me arrepentí" / "botón de arrepentimiento" van acá; "devolver lo que recibí" va a CambiosyDevoluciones |
| Mayorista | Card con razón social, CUIT, ubicación y productos + ticket | Sector `sales` · motivo `sales` (⚠ la tienda 3824 no tiene el motivo `wholeSale` ni el sector `mayorista`). ⚠ Definir si es solo ticket o ticket + derivación como el legacy |
| Envios · Cuotas · Sucursales | FAQ por prematch / Conocimiento | Sin card salvo que compitan con otro flujo. Se elimina la duplicación de Sucursales |
| MenuPrincipal | Sin equivalente | Ver configuración global |
| CyberWeek (×3) | No se migran | Estacionales |
| Hablar con una persona | Derivación nativa | Igual. Fuera de L–V 8–17: ticket |

# Hallazgos y puntos abiertos

**Configuración**

- **Menú principal** (7b3771f7): contenido sin leer (Grafana con 504).
- **Tienda Gen 6 (3824):** creada sin zona horaria, sin horario, sin canales, **sin integraciones activas** (cuenta 1928) y con CSAT automático invertido respecto del legacy. Trae un template de flujos en inglés que no corresponde a Tramontina. No tiene los motivos `wholeSale` ni `cancelOrder`.
- **Orquestador:** `Sucursales` duplicada; `SeguimientoCSAT` encendida sin descripción; `ConsultaFacturaA` apunta a un flujo inexistente (`SolicitarFacturaA`).
- **Activadores que se pisan:** "repuesto" (Repuestos vs Bordeadoras), "arrepentimiento" (CambiosyDevoluciones vs CancelacionPedido), "no llegó" vs "aún no llegó" (PedidoNoEntregado vs estado de pedido), "rotura" (ReclamoProducto vs pedido que llegó dañado).
- **Ticket + derivación** en Mayorista y CambiosyDevoluciones: el legacy crea un ticket y además deriva.
- **GestionFacturaA** no pide número de pedido (la FAQ de Factura A sí lo pide) y deriva sin sector, igual que PedidoNoEntregado.
- **CambiosyDevoluciones** deriva sin informar la política, aunque hay FAQ.
- **Sin feriados:** el horario no tiene calendario.

**FAQs (las corrige el cliente)**

- **FAQs que piden datos o prometen acciones que el bot no hace:**
  - "¿Cómo puedo solicitar una factura de mi compra?": "te voy a solicitar un e…".
  - "¿Qué debo hacer si me llegó un pedido incorrecto/incompleto?": "Te voy a tomar unos datos y un representante se comunicará con vos".
  - "Repuestos de un producto" y "Producto fuera de catálogo": "dejamos asentada su consulta" (no se registra nada).
- **Placeholder:** "Como cuido mis ollas?" empieza con "Hola X".
- **Duplicadas:** "Tienda fisica o local a la calle" y "Local físico o sucursales?" (casi el mismo texto). "¿Cuentan con retiro en sucursal?" dice "estamos trabajando para disponer de más sucursales".
- **Saludos dentro de la respuesta** ("Buen día", "Hola"): en Gen 6 el bot vuelve a saludar en mitad de la conversación.
- **Conocimiento "Cyber Monday" vencido** (30/11/2026) y 6 FAQs de Cyber deshabilitadas con datos de un evento pasado.
- **No hay FAQ mayorista** (condiciones, mínimo de 50 unidades).

## Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 16/12/2026 | v1 | Migración | Creación del documento a partir del JSON legacy (tienda 3164, bot 3059). Sin FAQs, horario, integraciones ni menú (Grafana con 504 y sin permiso del MCP de Snappy). Cyber Week no se migra. Sin bot de referencia | Relevamiento previo a la migración a Gen 6 | Tomas |
| 16/12/2026 | v2 | Migración | Con el MCP conectado: FAQs (36), Conocimientos, horario L–V 8–17, integraciones (VTEX, Envio Pack, Mercado Libre, WhatsApp, Mails) y sucursales (ninguna). Gen 6: cards nuevas de BGH y pedido incorrecto/incompleto; Factura A suma número de pedido; Cambios informa la FAQ antes de derivar; Mayorista con motivo `sales` (la 3824 no tiene `wholeSale`). Menú sigue pendiente (Grafana) | Tomas conectó el MCP a la tienda | Tomas |
