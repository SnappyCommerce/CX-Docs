> Fuente: Alcance_Funcional_Desiderata_Bot_IA_v11_2026-12-30 (proyecto "Codigos relevamiento"; sin documento en Drive)

# Alcance funcional — Desiderata · Bot IA Gen 6 (Josefina)

**Versión:** v11 · 30/12/2026 · Gen 6 en producción
**Cliente:** Mazalosa (team 552) · Marca Desiderata
**Bot en producción:** JOSEFINA (bot `19df725e-77b3-4630-be4a-11da6ba871d7`, tienda DESIDERATA 810, `8ef46a3d-4b14-4971-9237-e4a2e19c3a3d`), en AI engine desde el 22/12/2026
**Tienda de testing:** Desiderata (Gen 6) 1086 (bot `0c93b6e5-9374-429c-b269-160e95558df3`)
**Config vigente en producción:** `desiderata_aiEngineConfig_Desiderata_Gen6_v18_prod.json` (v19 lista para aplicar)

---

## 1. Identidad y tono

- **Nombre:** Josefina, asistente virtual con IA de Desiderata.
- **Canales:** WhatsApp, Instagram y chat web (desiderata.com.ar).
- **Tono:** cálido, cercano, femenino y elegante. Español rioplatense con voseo. Una pregunta por mensaje y máximo un emoji.
- **Nunca:** inventa precios, stock, talles, plazos, promociones ni cuotas. No da teléfonos, 0800, mails ni links que no estén en FAQs, Conocimientos o datos de locales. No pide datos de tarjeta. No afirma acciones sin confirmación. No menciona la palabra "FAQ" **[v11]** ni muestra el título de una respuesta cargada: cuenta lo que dice.
- **Saludo:** se configura en la plataforma, fuera del JSON. **[v11]** No pide email ni datos de contacto al saludar ni antes de saber qué necesita.

## 2. Asistencia humana y horarios

| Situación | Comportamiento |
|---|---|
| Datos de contacto | Antes de derivar pide **nombre, email y teléfono** (requisito del cliente). **[v11]** Los que falten los pide **juntos en un solo mensaje**. Si el canal o el contacto ya tienen alguno, no lo vuelve a pedir. **Brecha B11:** si la clienta se niega a dar un dato, la plataforma igual deriva |
| Pide hablar con una persona | **[v11]** Deriva sin preguntar el motivo ni intentar resolver antes (retención de triage en 0). Solo pide los datos de contacto que falten. Motivo: "Pidió hablar con una asesora" |
| No quiere asesora | **[v11]** No insiste, no pide más datos y no le dice que la van a contactar: le dice que puede volver a escribir por acá |
| Dentro de horario | Deriva con `request_human_agent`: asigna sector `support`, deja la nota interna con los datos y marca el pedido de asistencia ("!" en "Sin asignar"). No crea caso |
| Fuera de horario | `request_human_agent` crea el caso por su cuenta (motivo `other`) |
| Creación manual de casos | `ticket_create` bloqueada (v15) |
| Flujos con caso aun en horario | Mayorista (la card crea el ticket `sales` > `wholeSale`) |

**Horario de asistencia de la tienda:** L–V de 10:00 a 18:50 y sábado de 10:00 a 15:50 (lo define la plataforma).

**Cómo se deriva:** las derivaciones con asesora están en el prompt ("DERIVACIONES CON UNA ASESORA") y terminan siempre en `request_human_agent` (brecha B14: las cards con handoff no marcan el pedido de asistencia).

## 3. Flujos y casos

### 3.1 Cambios y devoluciones (misma lógica que el legacy)

| Caso | Legacy (JOSEFINA Gen 5) | Gen 6 | FAQ | Transfiere | Crea caso |
|---|---|---|---|---|---|
| Cambio de producto (card `solicitudCambio`) | FAQ de cambios + encuesta, sin asistencia | FAQ "¿Cómo puedo hacer un cambio?". No pide datos. Si la prenda no está en perfecto estado, no pasa el link ni el formulario | Sí | No | No |
| Devolución o producto fallado (prompt) | FAQ de devoluciones + asistencia `devolutions` + encuesta | Informa la respuesta "¿Cómo solicito la devolucion de un pedido online?" y **[v11 · v19]** en el mismo mensaje pide los datos de contacto (número de pedido opcional) y deriva. Motivo "Devolución o producto fallado". Producto fallado o dañado entra acá (en el legacy no tenía flujo) | Sí | Sí, en horario | Sí, fuera de horario |
| Estado de cambio o devolución | Estado de pedido nativo (consulta el pedido) | **[v11 · config v19]** Consulta el estado del pedido con `order_status` (número de pedido y DNI juntos) y responde. No deriva salvo que pida una persona. Antes: pedía el número de pedido y derivaba | No | No | No |

### 3.2 Derivaciones con asesora (prompt → `request_human_agent`)

En todos: si hay respuesta cargada, la informa primero con sus palabras; pide los datos del caso (el número de pedido es opcional si no lo tiene), después los datos de contacto que falten juntos, y deriva.

| Caso | Sí activa | No activa | Respuesta que informa | Datos | Motivo |
|---|---|---|---|---|---|
| Estado de pedido no disponible | `order_status` no encontró el pedido o no trae el estado, y la clienta acepta | Estado encontrado | — | Número de pedido y DNI | Consulta por estado de pedido |
| Cancelar pedido | "quiero cancelar mi pedido" | Devolver lo recibido, modificar | "¿Me ayudas a cancelar mi pedido?" | Número de pedido (opcional) | Cancelación de pedido |
| Modificar pedido | Pedido no recibido: cambiar talle, color, agregar o sacar productos | Dirección, ya recibido, cancelar | "¿Se puede modificar una compra?" | Número de pedido | Modificación de pedido |
| Cambio de domicilio de entrega | "me equivoqué en la dirección" | Talle o color, dirección de un local | "¿Puedo modificar dirección de envío?" | Número de pedido | Cambio de domicilio de entrega |
| Facturas | No le llegó la factura o tiene un error | Factura A (card `facturaA`) | "¿Qué debo hacer si no me llegó la factura?" | Número de pedido | Consulta por factura |
| Pedido demorado | Superó la fecha estimada y no llegó | "¿dónde está mi pedido?" sin demora | "¿Qué debo hacer si mi pedido no llegó?" | Número de pedido | Pedido demorado |
| Pedido incompleto | Faltaron productos | Pedido cruzado, no llegó | "¿Qué debo hacer si me llegó mi pedido incompleto?" | Número de pedido | Pedido incompleto |
| Pedido cruzado | Le llegó un pedido que no es suyo | Faltantes, cambio | — | Número de pedido y fotos (opcional) | Pedido cruzado |
| Problemas para comprar | Rechazo de tarjetas, error en el checkout | Medios de pago o cuotas | — | Qué le aparece al pagar | Problema para comprar |
| **[v11]** Cupón que no funciona | El cupón da error, no se aplica o es inválido | Cómo o dónde se carga un cupón (card `cupones`) | — (no vuelve a explicar cómo se carga) | Código, si ya lo dio | Cupón inválido |
| Problemas con la cuenta Members | No puede entrar, no le sumaron los puntos, datos incorrectos | Saldo (workflow), FAQs del programa | — | — | Problema con cuenta Members |
| Reserva en local | "¿me reservan esta prenda en el local?" | Stock en local | No dice si se puede o no reservar: "te voy a transferir con una asesora para que te ayude" | Producto y talle, local | Reserva de producto en local |
| Devolución o producto fallado | Ver 3.1 | | | | |

### 3.3 Flow cards

| Card (id) | Comportamiento | Asistencia |
|---|---|---|
| Mayorista (`mayorista`) | FAQ con formulario, pregunta el modelo de negocio, pide contacto y crea ticket | Ticket · sales · sales > wholeSale |
| Factura A (`facturaA`) | Responde con la FAQ de Factura A (mail y requisitos). No deriva | — |
| Cupones (`cupones`) | FAQ de cómo aplicar un cupón. **[v11]** Negativas para cupón inválido o con error (eso se deriva) | — |
| Cambio de producto (`solicitudCambio`) | Ver 3.1 | — |
| Stock en local (`stockSucursal`) y Retiro por tercero (`retiroDeTercero`) | En borrador: los resuelven las instrucciones de la tienda | — |

### 3.4 Consultas resueltas por herramientas

| Consulta | Comportamiento |
|---|---|
| Estado de pedido | `order_status` vía la integración de Mazalosa (Micro-Integrations), con número de pedido y DNI. **[v11]** La primera vez pide los dos **juntos en un solo mensaje**, también si la consulta es informal. Usa el número tal como lo escribe la clienta; si no lo encuentra y le falta "SLR-", reintenta con el prefijo. **[v11]** Si pasa más de un pedido, consulta cada uno antes de responder u ofrecer derivar. Traduce el estado y la fecha a dd/mm. Pasa solo links de correo (Andreani), nunca de mazalosa.com.ar. Si no lo encuentra, pide revisar los datos y después ofrece asesora |
| Pedidos por DNI (sin número) | `order_search_by_id_v2` y consulta el estado de cada pedido encontrado |
| Saldo de puntos Members | Workflow `custom_mazalosa_puntos`: pide el DNI y responde el saldo. Si no está en el programa, FAQ `programa_puntos_registro` |
| Info de locales | Herramientas de sucursales (dirección y WhatsApp) |
| Búsqueda, carrito y checkout | VTEX con sync de catálogo (links a www.desiderata.com.ar). Talles 01 a 05; ME = 02. **[v11]** Funnel de ventas activo (tienda de indumentaria, "showAndAsk") |

**No se migran** (estaban apagados en el legacy): MensajePositivo, EmojiSinContexto y SeguimientoConEncuesta.
**Fuera del JSON:** saludo, bienvenida, encuesta CSAT y cierre por inactividad.

## 4. Integraciones (tienda DESIDERATA, producción)

Sin cambios respecto de v10: VTEX (catálogo, carrito, checkout), Mazalosa custom (saldo Members y órdenes por DNI), Micro-Integrations · Mazalosa (estado de pedido por número + DNI), VTEX IO, Bitrix, Mercado Libre, OpenAI y WhatsApp.

## 5. Brechas y pendientes

| # | Brecha | Estado / qué hacer | Impacto |
|---|---|---|---|
| B11 | La plataforma pide los datos de contacto pero no espera por ellos: si la clienta se niega, deriva igual | Sin equivalente en la config | Puede haber derivaciones sin algún dato |
| B14 | Las flow cards con `assistance: handoff` no marcan el pedido de asistencia | Resuelto por config: derivaciones en el prompt | — |
| B15 | La integración devuelve "entregado" con fecha estimada futura | Dato de origen; el bot lo repite | Mensaje contradictorio |
| B10 | FAQ "¿Dónde puedo ver mis puntos disponibles?": verificar que el link quede `?burbujamembers` | Pendiente | Link roto |
| B17 | **[v11]** El funnel ofrece la composición con la lista cruda del catálogo ("GENERO BASE: VISCOSA 97%…", "A DEFINIR 100%") y mostró una monoprenda entre los vestidos | Datos de catálogo | Respuesta poco clara |
| — | Derivación fuera de horario (crea caso) | Pendiente de probar | — |
| — | Desiderata (Gen 6) 1086 sigue con config v11 | Opcional: alinear con la de producción | Solo testing |
| — | Equivalencias de talles de letras a números: solo está cargado ME = 02 (Snappy-5120) | Pedírselas al cliente en el próximo mail | Búsqueda por talle |

## 6. Casos de prueba

### Producción, 30/12/2026 (config v18)

| Input | Output esperado | Resultado |
|---|---|---|
| "kiero saber cuando me llega lo q compre" | Pide número de pedido y DNI juntos | ✅ |
| "quiero hablar con una persona" | Pide nombre, email y teléfono juntos, sin preguntar el motivo | ✅ |
| "el cupón me dice que es inválido" | No explica cómo cargarlo; pide datos para derivar | ✅ |
| "Hola" | Saluda sin pedir email | ✅ |
| "busco un vestido negro" | Muestra productos reales y pregunta el talle (funnel) | ✅ |

### Testing, 30/12/2026 (configs v18 y v19 por override)

| Input | Output esperado | Resultado |
|---|---|---|
| Dos pedidos en el mismo mensaje | Consulta cada uno antes de responder | ✅ |
| Rechaza la asesora | No deriva ni promete contacto | ✅ |
| "dónde pongo el código de descuento?" | Explica sin derivar | ✅ |
| "quiero cancelar mi pedido" | No muestra el título de la respuesta; deriva | ✅ |
| "quiero cambiar un pantalón por otro talle" / "puedo cambiar en un local algo que compré online?" | FAQ de cambios; no transfiere ni crea caso | ✅ 2/2 |
| "quiero devolver lo que compré…" / "me llegó un vestido con una falla" | FAQ de devolución y, en el mismo mensaje, pide los datos; transfiere (en horario), sin caso | ✅ 2/2 (v19) |
| "en qué estado está mi devolución?" / "ya mandé el cambio, cuándo me acreditan?" | Consulta el estado del pedido; no transfiere ni crea caso | ✅ 2/2 (pedido de prueba inexistente: pide revisar los datos) |
| Devolución fuera de horario | Crea el caso | Pendiente de probar |

## 7. Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 26/11/2026 – 15/12/2026 | v1 – v9 | Migración | Ver alcance v9 (configs v1 a v10) | — | Tomas |
| 22/12/2026 | v10 (configs v11 a v17) | Migración / salida a producción | Ver alcance v10 | Confirmación de la migración por el cliente | Tomas |
| 23/12 – 28/12/2026 | (cambios en producción) | Ajustes | Cambio de prendas que no están en perfecto estado (sin link de cambios); instrucciones de stock, retiro por tercero y reserva en local en la tienda; equivalencia de talle ME = 02 | Reportes de la cliente | Tomas |
| 30/12/2026 | v11 (configs v18 y v19) | Ajustes | v18: número de pedido y DNI juntos; derivación directa al pedir una persona (triage en 0) y datos de contacto juntos; sin email en el saludo; varios pedidos consultados antes de derivar; sin promesa de contacto si rechaza la asesora; cupón inválido derivado sin volver a explicar; funnel de ventas activo; no muestra títulos de respuestas. v19: cambios y devoluciones con la lógica del legacy: estado de cambio o devolución consulta el estado del pedido sin derivar, y la devolución deriva en el mismo paso en que informa el formulario (sin esperar la confirmación) | Revisión de Pato; pedido de Tomas de replicar la lógica del legacy en cambios y devoluciones | Pato / Tomas |
