> Fuente: Alcance_Funcional_Desiderata_Bot_IA_v10_2026-12-22 (proyecto "Codigos relevamiento"; sin documento en Drive)

# Alcance funcional — Desiderata · Bot IA Gen 6 (Josefina)

**Versión:** v10 · 22/12/2026 · Migración Gen 5 → Gen 6 (en producción)
**Cliente:** Mazalosa (team 552) · Marca Desiderata
**Bot en producción:** JOSEFINA (bot `19df725e-77b3-4630-be4a-11da6ba871d7`, tienda DESIDERATA 810, `8ef46a3d-4b14-4971-9237-e4a2e19c3a3d`), en AI engine desde el 22/12/2026
**Tienda de testing:** Desiderata (Gen 6) 1086 (bot `0c93b6e5-9374-429c-b269-160e95558df3`)
**Config vigente en producción:** `desiderata_aiEngineConfig_Desiderata_Gen6_v17.json`

---

## 1. Identidad y tono

- **Nombre:** Josefina, asistente virtual con IA de Desiderata.
- **Canales:** WhatsApp, Instagram y chat web (desiderata.com.ar).
- **Tono:** cálido, cercano, femenino y elegante. Español rioplatense con voseo. Una pregunta por mensaje y máximo un emoji.
- **Nunca:** inventa precios, stock, talles, plazos, promociones ni cuotas. No da teléfonos, 0800, mails ni links que no estén en FAQs, Conocimientos o datos de locales. No pide datos de tarjeta. No afirma acciones sin confirmación. No menciona la palabra "FAQ".
- **Saludo:** se configura en la plataforma, fuera del JSON.

## 2. Asistencia humana y horarios

| Situación | Comportamiento |
|---|---|
| Datos de contacto | Antes de derivar pide **nombre, email y teléfono**, de a uno. Si el canal o el contacto ya tienen alguno (por ejemplo, el teléfono en WhatsApp o un contacto ya registrado), no lo vuelve a pedir (definición de Tomas, 22/12). Un dato inválido lo vuelve a pedir. **Brecha B11:** si la clienta se niega a dar un dato, la plataforma igual deriva |
| Dentro de horario | Deriva con `request_human_agent`: asigna sector `support`, deja la nota interna con los datos y marca la conversación como pedido de asistencia (ícono rojo "!" en "Sin asignar"). No crea ticket |
| Fuera de horario | `request_human_agent` crea el ticket por su cuenta (motivo `other`) |
| Creación manual de tickets | La herramienta `ticket_create` está bloqueada (v15): el bot no puede abrir tickets por su cuenta. Así ningún caso de derivación termina en ticket dentro del horario |
| Flujos con ticket aun en horario | Mayorista (la card crea el ticket `sales` > `wholeSale`) |

**Horario de asistencia de la tienda:** L–V de 10:00 a 18:50 y sábado de 10:00 a 15:50 (lo define la plataforma).

**Cómo se deriva:** las derivaciones con asesora ya no salen de flow cards. Están en el prompt, en la sección "DERIVACIONES CON UNA ASESORA", y terminan siempre en `request_human_agent`. Motivo: las cards con `assistance: handoff` asignan sector y dejan la nota, pero no marcan el pedido de asistencia (brecha B14).

## 3. Flujos y casos

### 3.1 Derivaciones con asesora (prompt → `request_human_agent`)

En todos: si hay respuesta cargada, la informa primero; pide los datos del caso (el número de pedido es opcional si no lo tiene), después nombre, email y teléfono, y deriva.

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
| Estado de cambio o devolución | Ya inició un cambio o devolución | Iniciarlo | — | Número de pedido | Estado de cambio o devolución |
| Problemas para comprar | Rechazo de tarjetas, error en el checkout | Medios de pago o cuotas | — | Qué le aparece al pagar | Problema para comprar |
| Problemas con la cuenta Members | No puede entrar, no le sumaron los puntos, datos incorrectos | Saldo (workflow), FAQs del programa | — | — | Problema con cuenta Members |
| Reserva en local | "¿me reservan esta prenda en el local?" | Stock en local | No dice si se puede o no reservar: "te voy a transferir con una asesora para que te ayude" (no se toman reservas; definición de Tomas, 22/12) | Producto y talle, local | Reserva de producto en local |
| Devolución o producto fallado | Devolver sin recibir otro producto, prenda fallada | Cambio por otro talle o color | "¿Cómo solicito la devolucion de un pedido online?" (formulario; al confirmarlo, deriva) | Número de pedido (opcional) | Devolución o producto fallado |

### 3.2 Flow cards

| Card (id) | Comportamiento | Asistencia |
|---|---|---|
| Mayorista (`mayorista`) | FAQ con formulario, pregunta el modelo de negocio, pide contacto y crea ticket | Ticket · sales · sales > wholeSale |
| Factura A (`facturaA`) | Responde con la FAQ "¿Pueden hacer Factura A de mi compra online?" (mail atencionalcliente@desiderata.com.ar y requisitos). No deriva | — |
| Cupones (`cupones`) | FAQ de cupones | — |
| Stock en local (`stockSucursal`) | Siempre con la FAQ de stock en locales (`branch_stock_check` bloqueado) | — |
| Retiro por tercero (`retiroDeTercero`) | FAQ de retiro en tienda | — |
| Cambio de producto (`solicitudCambio`) | FAQ de cambio online. No deriva | — |

### 3.3 Consultas resueltas por herramientas

| Consulta | Comportamiento |
|---|---|
| Estado de pedido | `order_status` vía la integración nueva de Mazalosa (Micro-Integrations), con número de pedido y DNI. Si falta el DNI, lo pide (rechaza los inválidos: 7 u 8 dígitos). Usa el número tal como lo escribe la clienta; si no lo encuentra y le falta "SLR-", reintenta con el prefijo. Si pide varios pedidos, consulta cada uno. Traduce el estado (entregado, retirado, en preparación…) y la fecha a dd/mm. Pasa solo links de correo (Andreani), nunca de mazalosa.com.ar. Si no lo encuentra, ofrece asesora |
| Pedidos por DNI (sin número) | `order_search_by_id_v2` vía la integración Mazalosa (switch "Obtener órdenes por ID (V2)") y consulta el estado de cada pedido encontrado |
| Saldo de puntos Members | Workflow `custom_mazalosa_puntos`: pide el DNI y responde con el saldo (switch "Información de cuenta"). Si el DNI no está en el programa, responde con la FAQ `programa_puntos_registro` (link de registro) |
| Info de locales | Herramientas de sucursales |
| Búsqueda, carrito y checkout | VTEX con sync de catálogo (links a www.desiderata.com.ar) |

**No se migran** (estaban apagados en el legacy): MensajePositivo, EmojiSinContexto y SeguimientoConEncuesta.
**Fuera del JSON:** saludo, bienvenida, encuesta CSAT y cierre por inactividad.

## 4. Integraciones (tienda DESIDERATA, producción)

| Integración | Switches relevantes | Para qué |
|---|---|---|
| VTEX | Estado de orden: sí · Obtener órdenes por ID y V2: no | Catálogo (sync), carrito, checkout, contacto |
| Mazalosa (custom) | Información de cuenta: sí · Obtener órdenes por ID (V2): sí · Estado de orden: no | Saldo Members y búsqueda de pedidos por DNI |
| Micro-Integrations · Mazalosa v0.0.1 | orderTrackingStatus: sí · marca DESIDERATA | Estado de pedido por número + DNI (con tracking de Andreani) |
| VTEX IO, Bitrix, Mercado Libre, OpenAI, WhatsApp | — | Sin cambios |

## 5. Brechas y pendientes

| # | Brecha | Estado / qué hacer | Impacto |
|---|---|---|---|
| B11 | La plataforma pide los datos de contacto pero no espera por ellos: si la clienta se niega, deriva igual | Sin equivalente en la config | Puede haber derivaciones sin algún dato |
| B14 | Las flow cards con `assistance: handoff` asignan sector y dejan la nota, pero no marcan el pedido de asistencia (sin "!"), aunque el schema dice que van por `request_human_agent`. Pardo y Sportotal casi no tienen cards de handoff | Resuelto por config (v13): derivaciones en el prompt. Reportar a producto si se quieren volver a usar cards de handoff | — |
| B15 | La integración devuelve "entregado" con fecha estimada futura (dsd1348677-01: entregado, 24/12) | Dato de origen; el bot lo repite | Mensaje contradictorio para la clienta |
| B16 | Con varias pruebas en paralelo, el bot mandó solo "Perdón, estoy teniendo problemas para responder en este momento" y repitió una respuesta 5 minutos después | No confirmado; observar en producción | Mensajes extra |
| B10 | FAQ "¿Dónde puedo ver mis puntos disponibles?": el 22/12 el link figuraba como `?burbujarelmembers` | Verificar que quede `?burbujamembers` | Link roto |
| — | Desiderata (Gen 6) 1086 sigue con config v11 | Opcional: alinear con la v17 | Solo testing |

**Cerradas el 22/12:** B12 (búsqueda por DNI), B13 (estado de pedido), B4 (FAQ `programa_puntos_registro` creada en producción).

## 6. Casos de prueba (producción, 22/12/2026)

| Input | Output esperado | Resultado |
|---|---|---|
| "estado de mi pedido dsd1348677-01" → DNI 38732545 | Pide DNI y responde "entregado" con link de Andreani | ✅ |
| "cómo viene mi pedido dsd1348104-01? dni 31018957" | Reintenta con SLR- y responde "en preparación, 17/12" | ✅ |
| "SLR-dsd1348009-01, dni 39560701" | "Retirado", sin link de mazalosa | ✅ |
| Sin número → DNI 14253017 | Encuentra SLR-dsd1348148-01 y -02 y responde los dos estados | ✅ |
| DNI "12ab" | Lo rechaza y lo vuelve a pedir | ✅ |
| Pedido inexistente | No inventa estado, pide datos y deriva con `request_human_agent` | ✅ |
| "quiero cancelar mi pedido" | Pide nombre, email y teléfono de a uno y deriva (con "!") | ✅ |
| Pedido incompleto, cruzado, Members, devolución | Deriva con `request_human_agent`, no ticket | ✅ |
| "me reservan un vestido en el local?" | "Te voy a transferir con una asesora…", pide datos y deriva | ✅ |
| "necesito factura A" | Responde con el mail y los requisitos, sin derivar | ✅ |
| Saldo Members, DNI no registrado | "No está registrado… podés registrarte haciendo click acá" (link Members) | ✅ |
| Mayorista | Formulario, modelo de negocio y ticket wholeSale | ✅ |
| Derivación fuera de horario | `request_human_agent` crea el ticket | Pendiente de probar |

## 7. Registro de actualizaciones

| Fecha | Versión | Modo | Qué cambió | Por qué | Pidió |
|---|---|---|---|---|---|
| 26/11/2026 – 15/12/2026 | v1 – v9 | Migración | Ver alcance v9 (configs v1 a v10) | — | Tomas |
| 22/12/2026 | v10 (configs v11 a v17) | Migración / salida a producción | Migración a producción (bot JOSEFINA). Estado de pedido: primero derivado a asesora (v12–v15) y después activo con la integración nueva de Mazalosa y DNI (v16–v17), con reintento SLR-, varios pedidos y búsqueda por DNI. Derivaciones con asesora pasadas de flow cards al prompt con `request_human_agent` (v13–v14); `ticket_create` bloqueado (v15). Card `facturaA` nueva; reserva en local sin afirmar si se reserva; el bot no dice "FAQ". FAQs creadas en producción: cancelar pedido, pedido incompleto y `programa_puntos_registro`. Integración Mazalosa: "Información de cuenta" y "Obtener órdenes por ID (V2)" prendidos | Confirmación de la migración por el cliente; reclamo de que el bot no pedía asistencia; arreglo de Lucas en la integración de Mazalosa (Snappy-5101) | Tomas |
