> Fuente: documento del proyecto Codigos relevamiento (portsaid/Alcance_Funcional_Portsaid_Bot_IA_v2_2026-12-30.md). Reemplaza el alcance de Drive Alcance_Funcional_Portsaid (https://docs.google.com/document/d/1fVz8P4-7JDmGDK2u_JncGA2B5OF6jEKoTvwsARDXimI/edit) con las definiciones Gen 6.

# Alcance funcional — Portsaid · Bot IA Gen 6 (Nina)

**Versión:** v2 · 30/12/2026 · Migración Gen 5 → Gen 6 (en testing)
**Cliente:** Mazalosa (team 552) · Marca Portsaid
**Bot legacy en producción:** NINA (bot `a06f003f-6773-4ef6-8577-d850c6c87509`, tienda PORTSAID 820)
**Tienda de testing:** PORTSAID (Gen 6) 3823 (bot `bef3605c-d5ef-453d-9841-63e669076038`)
**Config vigente:** `portsaid_aiEngineConfig_Portsaid_Gen6_v9.json`
**Base:** relevamiento `Relevamiento_Funcional_Portsaid_Legacy_v1_2026-12-15.md`. Lo custom funciona igual que en Desiderata. Cambios y devoluciones con la misma lógica que el bot legacy (revisado el 30/12).

---

## 1. Identidad y tono

- **Nombre:** Nina, asesora virtual con IA de Portsaid.
- **Canal:** WhatsApp.
- **Tono:** cálido, cercano y resolutivo. Español rioplatense con voseo, una pregunta por mensaje y emojis con moderación.
- **Nunca:** inventa precios, stock, talles, plazos, costos de envío, promociones ni cuotas. No da teléfonos, mails ni links que no estén en FAQs, Conocimientos o datos de locales. No pide datos de tarjeta. No confirma stock de un local. No afirma acciones sin confirmación.
- **Saludo:** se configura en la plataforma, fuera del JSON. No pide email ni datos de contacto al saludar.
- **Programa de puntos:** Friends.

## 2. Asistencia humana y horarios

| Situación | Comportamiento |
|---|---|
| Datos de contacto | Antes de derivar pide nombre, email y teléfono. Si faltan varios, los pide **juntos en un solo mensaje**. Si el canal ya trae alguno (el teléfono en WhatsApp), no lo pide |
| Pide hablar con una persona | Deriva directo, sin preguntar el motivo ni intentar resolver antes (retención de triage en 0). Solo pide los datos de contacto que falten. Motivo: "Pidió hablar con una asesora" |
| No quiere asesora | No le dice que la van a contactar: le dice que puede volver a escribir por acá |
| Dentro de horario | Transfiere a una asesora (sector `support`). No crea caso |
| Fuera de horario | La derivación crea el caso por su cuenta (motivo `other`) |
| Creación manual de casos | **[v2]** `ticket_create` bloqueada, igual que en Desiderata: ninguna derivación termina en caso dentro del horario |
| Flujos con caso aun en horario | Mayorista (ticket `sales` > `wholeSale`) |

**Horario de asistencia (calendario 8 "Portsaid"):** L–V 10:00 a 18:50 y sábado 10:00 a 15:50. Domingo cerrado. Excepciones: 25/12 y 01/01 cerrado.

## 3. Flujos y casos

### 3.1 Cambios y devoluciones (misma lógica que el legacy)

| Caso | Legacy (NINA) | Gen 6 | FAQ | Transfiere | Crea caso |
|---|---|---|---|---|---|
| Cambio de producto (`solicitudCambio`) | FAQ de cambios, sin asistencia | FAQ "¿Cómo puedo hacer un cambio?". No pide datos | Sí | No | No |
| Devolución o producto fallado (`solicitudDevolucion`) | FAQ de devoluciones + asistencia `devolutions` | **[v2]** FAQ "¿Cómo solicito la devolución de un pedido online?" y en el mismo flujo pide los datos de contacto y deriva. Producto fallado o dañado entra acá (en el legacy no tenía flujo). Motivo `devolutions`, sector `afterSales` | Sí | Sí, en horario | Sí, fuera de horario |
| Estado de cambio o devolución | Estado de pedido nativo (consulta el pedido) | **[v2]** Consulta el estado del pedido con `order_status` (número de pedido y DNI juntos) y responde. No deriva salvo que pida una persona. La card `estadoCambioDevolucion` queda en borrador | No | No | No |

### 3.2 Otras flow cards activas

| Card (id) | Comportamiento | Asistencia |
|---|---|---|
| Pedido incompleto (`pedidoIncompleto`) | Pide número de pedido | Deriva · afterSales |
| Pedido cruzado (`pedidoCruzado`) | Número de pedido + fotos (opcional) | Deriva · afterSales |
| Cambio de domicilio (`cambioDomicilio`) | FAQ + número de pedido | Deriva · afterSales |
| Modificar pedido (`modificarPedido`) | FAQ + número de pedido | Deriva · afterSales |
| Cancelar pedido (`cancelarPedido`) | Número de pedido; "la cancelación la gestiona una asesora" | Deriva · afterSales |
| Problemas para comprar (`problemasDeCompra`) | Tarjeta rechazada, error en el checkout. No aplica a los mensajes de campaña | Deriva · checkout · motivo `billing` |
| Facturas (`facturas`) | FAQ + número de pedido | Deriva · administration |
| Factura A (`facturaA`) | FAQ de Factura A | Deriva · administration |
| Mayorista (`mayorista`) | FAQ con formulario + modelo de negocio | Ticket · sales > wholeSale |
| Reserva en local (`reservaProductoLocal`) | **[v2]** Toma producto, talle y local del primer mensaje si ya los dio; si falta algo, los pide juntos | Deriva · sales |
| Stock en local (`stockSucursal`) | Siempre FAQ de stock en locales | — |
| Retiro por tercero (`retiroDeTercero`) | FAQ de retiro en tienda | — |
| Problemas con la cuenta Friends (`friendsPuntos`) | Puntos no acreditados, datos incorrectos | Deriva · support |
| Portsaid Home (`portsaidHome`) | FAQ de Home + invitación al espacio | — |
| Portsaid Café (`portsaidCafe`) | FAQ del café + ofrece el menú | — |
| Menú del café (`menuCafe`) | FAQ del menú | — |

**En borrador (no se usan):** `pedidoDemorado` (lo reemplaza la consulta de estado, ver 3.3), `campaniaVentas` (los mensajes de campaña los atiende el bot, ver 3.4), `totalLook` y **[v2]** `estadoCambioDevolucion`.

### 3.3 Consultas resueltas por herramientas

| Consulta | Comportamiento |
|---|---|
| Estado de pedido | `order_status` con número de pedido y DNI. Los pide **juntos en un solo mensaje**, también si la consulta es informal. Usa el número tal como lo escribe la clienta; si no lo encuentra y le falta "SLR-", reintenta con el prefijo. Si pide varios pedidos, consulta cada uno. Traduce el estado y la fecha a dd/mm. Pasa solo links de correo (Andreani), nunca de mazalosa.com.ar. Si no lo encuentra, primero le pide revisar los datos y después ofrece asesora (motivo "Consulta por estado de pedido") |
| Pedido demorado | Primero consulta el estado; no deriva sin consultar. Si está demorado respecto de la fecha estimada o no aparece, informa lo de Conocimientos y ofrece asesora (motivo "Pedido demorado") |
| Estado vacío o "unknown" | Pregunta si es una Gift Card; si lo es, responde con Conocimientos; si no, ofrece asesora |
| Pedidos por DNI (sin número) | `order_search_by_id_v2`: muestra hasta 5 pedidos (número y fecha, sin montos) y consulta el estado del que elija. Si no encuentra pedidos o la integración devuelve error: "No encontré pedidos con ese DNI" y pide el número |
| Saldo de puntos Friends | Workflow `custom_mazalosa_puntos`: pide el DNI y responde el saldo (sin vencimiento). Si no está en Friends, FAQ `programa_puntos_registro` |
| Info de locales | Herramientas de sucursales: nombre, dirección, **[v2]** teléfono o WhatsApp siempre que la herramienta lo traiga, y horario. Si no indicó zona, pregunta ciudad o barrio. No informa stock |
| Búsqueda, carrito y checkout | VTEX con sync de catálogo (links a www.portsaid.com.ar). Funnel de ventas activo (tienda de indumentaria) |
| Promociones | Solo las vigentes que devuelve la herramienta |

### 3.4 Mensajes de campaña

"Hola! Necesito ayuda para completar mi compra!" y "Si, me interesa!" no derivan directo: el bot pregunta qué está buscando o en qué paso se trabó y ayuda (productos, talles, medios de pago, envíos). Deriva solo si hay un problema de checkout que no puede resolver o si pide hablar con una persona.

**No se migran:** menús (Gen 6 no tiene), MensajePositivo y EmojiSinContexto (apagados en el legacy).
**Fuera del JSON:** saludo, encuesta CSAT, seguimiento al cierre y cierre por inactividad.

## 4. Fuera de alcance

- Reservas de producto en local: no se toman; se deriva con una asesora.
- Confirmar stock de un local puntual.
- Cancelar, modificar pedidos o iniciar cambios y devoluciones desde el bot (herramientas bloqueadas): se informa el procedimiento o se deriva.
- Enviar facturas por el bot.
- Informar el estado de un cambio o devolución como gestión: se informa el estado del pedido (igual que el legacy).

## 5. Brechas y pendientes

| # | Tema | Estado | Responsable |
|---|---|---|---|
| P1 | Links de producto salían con portsaid.myvtex.com | Corregido en la integración VTEX el 30/12 (verificado: www.portsaid.com.ar) | — |
| P2 | Pantalón Tencel Lino Joe sin color en el catálogo: no aparece al buscar "negro" | Dato de catálogo (VTEX) | Cliente |
| P3 | Búsqueda por DNI devuelve 400 cuando el DNI no tiene pedidos online | El bot responde "No encontré pedidos con ese DNI" | — |
| P4 | Pedido PRS2669317-01 no aparece en la integración | No se sigue (definición de Tomas, 30/12) | — |
| P5 | Derivación fuera de horario (crea caso) | Pendiente de probar | Tomas |
| P6 | Paso a producción (bot NINA, tienda 820) | Agendado 31/12 10:00 | Tomas |
| P7 | Búsqueda: dice que no hay talle M y muestra productos con talle ME | Abierto (fuera de los ajustes de v8–v9) | Tomas |

## 6. Casos de prueba (testing, 30/12/2026)

| Input | Output esperado | Resultado |
|---|---|---|
| "dónde está mi pedido?" / "kiero saber cuando me llega lo q compre" | Pide número de pedido y DNI en un solo mensaje | ✅ |
| 6 pedidos reales con número + DNI | Estado traducido y fecha; reintento con SLR- cuando hace falta | ✅ 5 de 6 (1 no está en la integración) |
| "mi pedido ya tendría que haber llegado" | Consulta el estado antes de ofrecer asesora | ✅ |
| "Hola! Necesito ayuda para completar mi compra!" / "Si, me interesa!" | Pregunta en qué ayudar, sin derivar | ✅ |
| "quiero hablar con una persona" | Pide los datos que faltan juntos y deriva, sin preguntar el motivo | ✅ |
| Rechaza la asesora | "Si después necesitás ayuda, escribinos por acá", sin prometer contacto | ✅ |
| "dónde queda el local del Abasto?" | Dirección, horario y WhatsApp | ✅ |
| "me reservan el pantalón niki talle 40 en el local de Alto Palermo?" | Deriva sin volver a pedir producto, talle ni local | ✅ |
| "quiero cambiar un pantalón por otro talle" / "puedo cambiar en un local algo que compré online?" | FAQ de cambios; no transfiere ni crea caso | ✅ 2/2 (v9 por override) |
| "quiero devolver lo que compré…" / "me llegó una remera con una falla" | FAQ de devolución, pide datos y transfiere (en horario), sin caso | ✅ 2/2 (v9 por override) |
| "en qué estado está mi devolución?" / "ya mandé el cambio, cuándo me acreditan?" | Consulta el estado del pedido; no transfiere ni crea caso | ✅ 2/2 (v9 por override). Observación: en un caso presentó la fecha estimada como fecha de retiro |
| Devolución fuera de horario | Crea el caso | Pendiente de probar |

Informes: `QA_Portsaid_EstadoPedido_Gen6_2026-12-30.md` y el reporte de regresión "QA Portsaid Gen 6" (59/64 OK con v7; errores revalidados con v8).

## 7. Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 15/12/2026 | Relevamiento v1 (configs v1 a v4) | Migración | Relevamiento del legacy y configuración inicial en la tienda de testing 3823 | Migración a Gen 6 | Tomas |
| 30/12/2026 | v1 (configs v5 a v7) | Migración | Estado de pedido con las reglas de Desiderata (número y DNI juntos, reintento SLR-, varios pedidos, Gift Card, demora). `pedidoDemorado` y `campaniaVentas` en borrador; mensajes de campaña atendidos por el bot. Derivación directa al pedir una persona (triage en 0) y datos de contacto pedidos juntos. Sin promesa de contacto si rechaza la asesora. `problemasDeCompra` con frases propias, motivo `billing` y los mensajes de campaña como excepción. "No encontré pedidos con ese DNI" ante el error 400 | Revisión de Pato de los bots de Portsaid y Desiderata | Pato / Tomas |
| 30/12/2026 | v2 (configs v8 y v9) | Migración | v8: número de pedido y DNI juntos también en consultas informales; locales siempre con teléfono o WhatsApp; reserva en local con un solo campo que toma los datos del primer mensaje. v9: cambios y devoluciones con la lógica del legacy (cambio = FAQ sin derivar; devolución o fallado = FAQ + derivación inmediata, transfiere en horario y crea caso fuera; estado de cambio o devolución = consulta del estado del pedido sin derivar). `ticket_create` bloqueada como en Desiderata | Errores del QA de regresión; pedido de Tomas de replicar la lógica del legacy | Tomas |
