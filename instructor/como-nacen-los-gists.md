# Cómo nacen los gists: del PRD mínimo al contrato de cada fase

> Documento de instructor. No se entrega al alumno junto con los gists: sirve para explicar, antes de abrir cada módulo, de dónde sale el material de esa fase y en qué momento se fijó cada decisión. El alumno ve una píldora de 30 segundos en el guion; aquí está el contexto completo, el prompt generador y la comprobación de equivalencia.

---

## 0. Principio

Ningún gist cae del cielo ni es un contrato cerrado recibido de antemano. Cada uno es el resultado de aplicar **el mismo método que se enseña en el curso**, una capa más arriba:

```text
PRD.md (necesidad del negocio)
  + registro de decisiones fijadas hasta la fecha
  + contexto de los gists y del código ya construidos
  + prompt de redacción
  → gist de la fase
  → cambio OpenSpec → implementación → verificación
```

Por eso las etiquetas `ORIGINAL` y `EXTENSIÓN` que aparecen en los gists se leen en clase como:

- **DEL PRD:** lo que el negocio pide de forma explícita en `PRD.md`.
- **DECISIÓN DEL CURSO:** lo que fijamos para poder construir y verificar sin ambigüedad (textos literales, formatos, límites, clases visuales, reglas de seguridad).

**Qué promete y qué no promete el prompt generador:** con el contexto completo y el registro de decisiones, un prompt bien acotado reproduce **el mismo contrato** (mismos `REQ-*`, mismos escenarios, mismos textos literales, mismas rutas). No promete igualdad carácter por carácter: los literales se copian del registro de decisiones, no se «inventan» con el prompt. La comprobación de equivalencia de cada ficha es la lista de elementos que deben coincidir; si falta algo, se añade la decisión ausente al registro en lugar de cargar el prompt de adjetivos.

---

## 1. Registro de decisiones del curso

Cada decisión se toma **una sola vez**, en el módulo donde aparece por primera vez, y de ahí en adelante se hereda.

| Decisión fijada | Por qué | Módulo | Alternativa descartada |
|---|---|---|---|
| Toda la UI en español; precios `en-US` con dos decimales (`$59.90`) | Lo pide el negocio y evita ambigüedad en caja | 3 (`REQ-TR-01`) | Formato local del navegador |
| Un toast por cada mensaje de validación, nunca agrupado | Dos campos inválidos deben dar dos avisos distinguibles | 3 (`REQ-TR-02`) | Un aviso resumen |
| Tokens visuales: `bg-amber-400` para lo activo, `bg-indigo-600` para acciones, `bg-gray-100` de fondo | Identidad estable del quiosco | 3 (`REQ-TR-03`) | Cambiar color por sección |
| Sin sesión ni cuenta de cliente; solo `ADMIN` y `COCINA` | El quiosco es público y no guarda datos personales | 3–4 (`REQ-DATA-01`, `REQ-AUTH-01`) | Registro de clientes |
| Contraseñas cifradas y distintas por cuenta, leídas de configuración | Ningún secreto real entra al repositorio | 4 (`REQ-AUTH-07`) | Una contraseña compartida |
| Mensaje genérico único `Credenciales inválidas` | No revelar qué correos existen | 4 (`REQ-AUTH-02`) | «Correo no registrado» |
| Último `ADMIN` activo no se desactiva ni degrada | Evitar dejar el sistema sin administración | 4 (`REQ-AUTH-05`) | Permitir borrarlo |
| Seis categorías fijas en orden `1..6` con icono propio | Orden e iconos son parte del contrato visual | 5 (`REQ-CAT-01..02`) | Orden por alfabeto |
| `slug` único, minúsculas y `[a-z0-9-]+`; icono `/icon_{slug}.svg` | Rutas estables y archivo predecible | 5 (`REQ-CAT-03`) | ID numérico en la URL |
| Categoría inactiva → `404`; no borrar con productos | Proteger integridad del catálogo | 5 (`REQ-CAT-04..05`) | Borrado en cascada |
| 59 productos con ids `1..59`, nombres y precios literales, sin «limpiar» espacios ni duplicados | Reproducibilidad exacta del dataset | 6 (`REQ-CATALOG-04..05`) | Normalizar nombres |
| 10 filas por página; búsqueda por nombre sin distinguir mayúsculas | Listado manejable y búsqueda tolerante | 7 (`REQ-PROD-01..03`) | Listado completo sin paginar |
| Mensajes literales de validación, incluido el texto fijado en la rama de `price` | Textos congelados para coincidir en todas las fases | 7 (`REQ-PROD-10`) | Mensajes «corregidos» |
| Selector de imagen configurable (assets locales o URL), sin credenciales externas | El curso no depende de cuentas de terceros | 7 (`REQ-PROD-09`) | Subida a un servicio cerrado |
| `available = true` por defecto, motivo opcional y `stock` opcional | Los 59 productos nacen comprables | 8 (`REQ-AVAIL-01`) | Ocultar el producto |
| Toggle de disponibilidad sin rellenar el formulario | Cambio rápido desde la tabla | 8 (`REQ-AVAIL-04`) | Editar ficha completa |
| Carrito en memoria, propio de cada navegador, se borra al recargar | Paridad con el comportamiento acordado | 9 (`REQ-CART-01`, `REQ-CART-07`) | Persistir en base de datos |
| Límite 1..5 en los botones `+`/`-`, no en «Agregar» | Comportamiento fijado y documentado | 9 (`REQ-CART-05`) | Limitar también «Agregar» |
| «El pedido esta vacio» y «No hay ordenes Pendientes» exactos, sin tildes | Textos literales congelados | 9, 12 | Corregir ortografía |
| Pago simulado `PAYMENT_MODE=sandbox`, dos métodos, sin datos de tarjeta, fallo con `PAYMENT_SIMULATE=fail` | Probar el flujo completo sin pasarela ni datos sensibles | 10 (`REQ-PAYMENT-01..04`) | Pasarela real |
| Total recalculado siempre en servidor; `reference` opaca y 15 min de validez | El navegador no decide el importe | 10 (`REQ-PAYMENT-02`) | Confiar en el total enviado |
| Pago y orden en una sola transacción; `Order.paymentId` obligatorio y único | Sin pago confirmado no existe `Order`, y un pago no sirve para dos | 3, 10–11 (`REQ-DATA-05`, `REQ-PAYMENT-05`) | Dos escrituras separadas |
| Ticket `DDMM-001` (8 caracteres), últimos 3 dígitos grandes y ámbar; `UNIQUE (serviceDay, ticketNumber)` con reintento | Legible de un vistazo en el mostrador; consecutivo corto que se reinicia cada día | 11 (`REQ-ORDER-07`) | UUID largo |
| Toast de éxito solo tras la confirmación del servidor | Evitar anunciar éxito ante un fallo | 11 (`REQ-ORDER-01`) | Mostrar éxito al pulsar |
| Pantalla de ticket vuelve sola a `/` tras 8 segundos | Suponer que el ticket ya se imprimió y liberar el quiosco | 11 | Permanecer en el ticket |
| Polling de 1000 ms en cocina y tablero público | «Casi al instante» sin recargar ni conexión permanente | 12–13 (`REQ-KITCHEN-02`, `REQ-DELIVERY-01`) | Recarga manual o 10 s |
| Top 5 de órdenes listas no entregadas, más recientes primero | El tablero público no se llena ni muestra lo ya recogido | 13 (`REQ-DELIVERY-02`) | Mostrar todas |
| `PENDING → READY → DELIVERED` sin retroceso y con marcas de tiempo idempotentes | Trazabilidad y seguridad ante dobles clics | 12–13 (`REQ-KITCHEN-05`, `REQ-DELIVERY-04..05`) | Permitir volver a pendiente |

---

## 2. Caso fundacional: cómo surge `T-transversal.md` de `PRD.md`

`T-transversal.md` es el gist más denso y, sin embargo, **no necesita más entrada que el `PRD.md` y el registro de decisiones**. Es el mejor ejemplo para demostrar a los alumnos que el material no era secreto: es una lectura estructurada del encargo.

### 2.1 Derivación, frase por frase

| `PRD.md` dice | Decisión del registro | Resultado en `T-transversal.md` |
|---|---|---|
| «la interfaz está en español» | — | `REQ-TR-01`: toda la UI en español |
| «los precios se muestran siempre en dólares de Estados Unidos» | `en-US`, dos decimales | `REQ-TR-01` + escenario `59.9 → $59.90` |
| «si falta [el nombre], el sistema lo indica» | un toast por `issue.message` | `REQ-TR-02` + contrato `OrderSchema` (`Tu Nombre es Obligatorio`) |
| «cualquier persona puede usarlo sin registrarse» | sin sesión de cliente, rutas públicas | columna **Roles** = `Público` en las rutas del quiosco |
| «solo el personal (administrador y cocina) necesita cuenta» | dos roles, sin tercer rol | columna **Roles** = `ADMIN, COCINA` en `/admin/*` |
| «ve los pedidos … actualizados casi al instante, sin recargar» | polling de 1000 ms | filas 5, 6, 8 y 9 del inventario |
| «paga y recibe un ticket con el número de pedido» | `DDMM-001`, últimos 3 dígitos ámbar, 8 s → `/` | filas 24–27, `PaymentSchema` y bloque «Textos y jerarquía visual del ticket» |
| «pagar con tarjeta simulada o en efectivo en mostrador» | `TARJETA` / `EFECTIVO`, sin datos bancarios | `PaymentSchema` y textos de la pantalla de pago |
| «si el pago falla, no se crea ningún pedido y el carrito sigue igual» | `PAYMENT_SIMULATE=fail`, transacción única | filas 25–27 y nota de reparto entre fases |
| «no guarda datos personales ni historial de compras» | sin `Order.userId`, sin perfil de cliente | restricciones transversales y ausencia de rutas de historial público |
| 9 funciones numeradas de «Qué debe permitir el sistema» | mapear cada una a vista/endpoint y asignar roles | inventario de 27 filas |
| Nombres del negocio (Logo, categorías, Mi Pedido, Ordenes Listas…) | fijar piezas y clases visuales del registro | inventario pieza por pieza y lista de mensajes UX literales |

### 2.2 Prompt generador (con `PRD.md` + registro de decisiones como contexto)

> «Toma el `PRD.md` adjunto y el registro de decisiones del curso. Redacta el gist transversal en español para un quiosco construido con Laravel Rust, Inertia y React, con cuatro bloques: (1) requisitos transversales `REQ-TR-*` de idioma, moneda, notificaciones toast, tokens visuales y seguridad global, cada uno con su escenario WHEN/THEN; (2) tabla numerada de rutas, vistas y endpoints derivada de las 9 funciones del PRD, con columnas `# | Ruta | Tipo | Parámetros | Descripción | Roles | Origen`, usando `DEL PRD` o `DECISIÓN DEL CURSO` en la última columna; (3) inventario pieza por pieza de layout, vistas y componentes con su responsabilidad exacta; (4) contratos de validación exactos (`OrderSchema`, `OrderIdSchema`, `SearchSchema`, `ProductSchema`, `CategorySchema`, `LoginSchema`, `UserCreateSchema`, `PaymentSchema`), textos de pago, jerarquía visual y retorno automático del ticket, y lista de mensajes UX literales. Conserva literalmente los textos y formatos del registro de decisiones; no añadas funcionalidad que no aparezca en el PRD, no inventes `REQ-*` nuevos, no nombres proyectos externos y entrega solo el gist, sin código.»

### 2.3 Comprobación de equivalencia

El gist generado es equivalente si contiene:

- [ ] `REQ-TR-01` (español + `en-US` + escenario `$59.90`) y `REQ-TR-02` (un toast por `issue.message` + escenario de dos campos inválidos).
- [ ] Las 27 filas del inventario de rutas, con sus roles y la nota sobre mutaciones y reparto entre módulos 10 y 11.
- [ ] El inventario pieza por pieza (layout raíz, `Logo`, `Heading`, `GoBackButton`, `ToastNotification`, sidebar, tarjetas, formularios, páginas de administración y el aviso de no replicar archivos vacíos).
- [ ] Los ocho contratos de validación, los textos de pago, la jerarquía `Ticket #DDMM-` + 3 dígitos ámbar, el retorno a `/` tras 8 segundos y la lista completa de mensajes UX literales.

### 2.4 Entrega dosificada

Aunque se redacta desde el principio, **no se entrega entero de una vez**:

| Módulo | Parte que se comparte |
|---|---|
| 3 | `REQ-TR-01..02` (junto con `00-convenciones-y-datos.md`) |
| 7 | Inventario de vistas, componentes y contratos de validación (§13, §14, §15) |
| 10 | Rutas y textos de pago |
| 13 | Textos y jerarquía visual del tablero |

El alumno recibe cada bloque cuando ya tiene el contexto para entenderlo, igual que los demás gists.

---

## 3. Fichas por gist de fase

Cada ficha sigue el mismo patrón: **contexto disponible → prompt generador → decisión nueva → comprobación**. Los prompts están escritos para usarse con el `PRD.md`, el registro de decisiones y los gists ya entregados como adjuntos.

### 3.1 `00-convenciones-y-datos.md` (Módulo 3)

- **Contexto:** `PRD.md` + `T-transversal.md` (parte 1) + decisiones de idioma, moneda, toasts, tokens y seguridad.
- **Prompt:** «Con el `PRD.md` y la parte 1 de `T-transversal.md`, redacta el gist de convenciones y modelo de datos: (1) `REQ-TR-03..05` de tokens visuales, convenciones de secretos y seguridad global con límites de entrada y protección de rutas; (2) las siete entidades `User`, `Session`, `Category`, `Product`, `Order`, `OrderProducts` y `Payment` (`REQ-DATA-01..09`) con campos, nulos, unicidades y relaciones, sin `Order.userId` ni rol de cliente; (3) el diagrama y las reglas de integridad (`REQ-DATA-07`), con `Order.paymentId` obligatorio y único y `UNIQUE (serviceDay, ticketNumber)`; (4) los tipos compartidos de `REQ-DATA-08`, el manifiesto de assets (logo, 6 iconos, 59 fotos) y la lista de variables de entorno. Conserva los nombres de campo y los literales del registro de decisiones; no escribas código.»
- **Decisión nueva:** la base de datos es la última palabra: sin `Payment` confirmado no puede existir `Order`, y el ticket es único por día con formato corto.
- **Comprobación:** `REQ-DATA-01..09` + `REQ-TR-03..05`, siete entidades, unicidades, `ON DELETE RESTRICT` salvo `Session.userId`, tipos compartidos, 66 assets, variables de entorno.

### 3.2 `T-transversal.md` (Módulos 3, 7, 10 y 13)

- **Contexto:** `PRD.md` + registro de decisiones (caso completo en la sección 2).
- **Prompt:** el de la sección 2.2.
- **Decisión nueva:** un único contrato literal para toda la aplicación, revelado por partes.
- **Comprobación:** la de la sección 2.3.

### 3.3 `01-autenticacion.md` (Módulo 4)

- **Contexto:** `PRD.md` + `00-convenciones-y-datos.md` + `T-transversal.md` (parte 1) + tabla de rutas.
- **Prompt:** «Redacta el gist de autenticación para el personal del quiosco a partir del `PRD.md`, el modelo de datos y la tabla de rutas. Incluye `REQ-AUTH-01..09`: solo `ADMIN` y `COCINA` se autentican y el cliente queda público; `/login` con el mensaje literal único `Credenciales inválidas` para correo inexistente, clave errónea y cuenta inactiva; `/logout`; protección del prefijo `/admin/*` con `401` en endpoints y `403` por rol insuficiente; `/admin/users` solo para `ADMIN` sin exponer hashes y con protección del último administrador activo; seed de dos cuentas con contraseñas desde variables de entorno; `createdAt` en `User` y `Session`, y encabezado de sesión en el sidebar sin desplazar el diseño. Añade escenarios WHEN/THEN y la matriz RBAC completa; no añadas registro público ni rol de cliente.»
- **Decisión nueva:** dos roles, mensaje genérico y contraseñas distintas por cuenta sin secretos en el repositorio.
- **Comprobación:** `REQ-AUTH-01..09`, matriz RBAC (público + personal), `Credenciales inválidas`, `SEED_ADMIN_PASSWORD` / `SEED_COCINA_PASSWORD`, sin `SEED_CLIENTE_PASSWORD`.

### 3.4 `02-categorias.md` (Módulo 5)

- **Contexto:** PRD + modelo de datos + autenticación + inventario de componentes.
- **Prompt:** «Redacta el gist de categorías (`REQ-CAT-01..05`) con el `PRD.md`, las entidades `Category` y `Product` y la matriz RBAC. Fija el seed de seis categorías en orden exacto `1..6` (`Café`, `Hamburguesas`, `Pizzas`, `Donas`, `Pasteles`, `Galletas`) con `slug` e icono, la navegación lateral `OrderSidebar` + `CategoryIcon` 64x64 con resaltado `bg-amber-400`, el CRUD de `/admin/categories` solo para `ADMIN` con `slug` único y recálculo del icono al cambiarlo, la ruta inexistente o inactiva con «Categoría no encontrada», y el bloqueo de borrado cuando existan productos. Incluye escenarios y no modifiques nombres ni orden.»
- **Decisión nueva:** las seis categorías y su orden son contrato, no preferencia estética.
- **Comprobación:** `REQ-CAT-01..05`, seis nombres exactos, orden `1..6`, iconos, `404`, bloqueo de borrado.

### 3.5 `03a-catalogo.md` (Módulo 6)

- **Contexto:** PRD + categorías + `T-transversal.md` (§15, §16).
- **Prompt:** «Redacta el gist del catálogo (`REQ-CATALOG-01..05`) a partir del `PRD.md`, las categorías y el inventario de componentes. Describe el layout de tres columnas (sidebar, catálogo con scroll y «Mi Pedido»), la ruta `/order/[category]` y la redirección de `/` a `/order/cafe`, la `ProductCard` con imagen 400x500, nombre, precio en USD y botón «Agregar», el mensaje «No hay productos en esta categoría», el grid por breakpoints y el seed idempotente de los 59 productos exactos del dataset, sin limpiar duplicados ni espacios. Añade escenarios y conserva clases y textos literales.»
- **Decisión nueva:** el dataset se reproduce tal cual; la portada del starter desaparece y `/` lleva al quiosco.
- **Comprobación:** `REQ-CATALOG-01..05`, tres columnas, grid `1 / xl:2 / 2xl:4`, tarjeta y 59 productos sin normalizar.

### 3.6 `A-dataset.md` (Módulo 6)

- **Contexto:** `PRD.md` + categorías + decisión «59 productos exactos».
- **Prompt:** «Genera el archivo de dataset del seed con exactamente 59 filas, en el orden `1..59`, con columnas `id | nombre | precio | imagen | categoría`, repartidas en `14 / 8 / 11 / 14 / 6 / 6` para las seis categorías en orden. Conserva literalmente cada nombre —incluidos duplicados y espacios finales— y cada precio, y usa los nombres de imagen del manifiesto de assets. No corrijas ortografía, no dedupliques y no añadas productos.»
- **Decisión nueva:** los datos de prueba son inmutables y verificables por conteo y por fila.
- **Comprobación:** ids `1..59`, totales por categoría `14/8/11/14/6/6`, nombres y precios literales, sin limpieza.

### 3.7 `03b-admin-productos.md` (Módulo 7)

- **Contexto:** PRD + catálogo + dataset + `T-transversal.md` (§13, §14, §15).
- **Prompt:** «Redacta el gist de administración de productos (`REQ-PROD-01..14`) con el `PRD.md`, el catálogo y el inventario de componentes. Incluye listado de 10 filas por página con navegación « / », búsqueda por nombre sin distinguir mayúsculas y mensaje «La búsqueda no puede ir vacia», alta y edición con `ProductForm`, selector de imagen configurable sin credenciales externas, «Imagen Actual:» y conservación de la imagen cuando no se elige otra, validaciones literales de `ProductSchema` —incluido el texto fijado en la rama numérica de `price`—, un toast por error, pantalla «Producto No Encontrado» y rechazo de borrado cuando existan `OrderProducts`. No reescribas ningún mensaje.»
- **Decisión nueva:** la administración es solo `ADMIN`, pagina de 10 en 10 y no borra lo que ya aparece en pedidos.
- **Comprobación:** `REQ-PROD-01..14`, 10 filas, búsqueda insensible, textos literales de §15, imagen conservada, borrado protegido.

### 3.8 `04-disponibilidad.md` (Módulo 8)

- **Contexto:** PRD + administración de productos + catálogo.
- **Prompt:** «Redacta el gist de disponibilidad (`REQ-AVAIL-01`, `02`, `04`, `05`) a partir del `PRD.md` y el catálogo. Añade `available = true` por defecto, motivo opcional y `stock` opcional; badge «No disponible» con «Agregar» deshabilitado en la tarjeta; toggle «Disponible» en `/admin/products` sin rellenar el resto del formulario y efecto inmediato en la siguiente petición. Deja `REQ-AVAIL-03` (validación al confirmar pedido) y la cláusula `addToOrder` **especificadas pero sin implementar** hasta que existan carrito y orden, indicando en qué módulo se resolverán. No cambies el aspecto de los productos disponibles.»
- **Decisión nueva:** apagar un producto no lo oculta; la comprobación en servidor se pospone a cuando exista `createOrder`.
- **Comprobación:** `REQ-AVAIL-01`, `02`, `04`, `05`, badge y botón deshabilitado, toggle inmediato, `REQ-AVAIL-03` fechado al Módulo 11.

### 3.9 `05-carrito.md` (Módulo 9)

- **Contexto:** PRD + catálogo + disponibilidad + `T-transversal.md` (§15).
- **Prompt:** «Redacta el gist del carrito «Mi Pedido» (`REQ-CART-01..05`, `07`) a partir del `PRD.md`, el catálogo y la disponibilidad. Define una lista de ítems en memoria, sin persistencia entre recargas y propia de cada navegador; las cinco acciones exactas (`addToOrder`, `increaseQuantity`, `decreaseQuantity`, `removeItem`, `clearOrder`); `ProductDetails` con cantidades `1..5`, subtotal y controles `-`/`+`; `OrderSummary` con «Mi Pedido», «El pedido esta vacio», «Total a pagar:», «Tu Nombre» y «Confirmar Pedido»; el límite 5 aplicado en `+` y documentado como no aplicado en «Agregar»; y el vaciado al cerrar sesión del personal. Deja `REQ-CART-06` y el vaciado tras pago para el módulo de órdenes; no añadas tabla de carrito ni sesión de cliente.»
- **Decisión nueva:** paridad en el estado en memoria, incluida la pequeña inconsistencia documentada del límite.
- **Comprobación:** `REQ-CART-01..05` y `07`, cinco acciones, límites `1..5`, textos literales, sin persistencia, sin `REQ-CART-06`.

### 3.10 `06-payment.md` (Módulo 10)

- **Contexto:** PRD + modelo de datos (`Payment`, `Order.paymentId`) + carrito + tabla de rutas.
- **Prompt:** «Redacta el gist de pagos (`REQ-PAYMENT-01..04`, `06`) a partir del `PRD.md` y el modelo de datos. El pago es condición de existencia de la orden: `Order.paymentId` obligatorio y único; modo `sandbox` con «Pago con Tarjeta» y «Efectivo en mostrador», sin pedir ni guardar datos bancarios; pantalla `/payment` con nombre, resumen, `Total a pagar:`, «Pagar ahora» y total recalculado en servidor; `startPayment` crea un `Payment` en `PENDING` con `reference` opaca y caducidad de 15 minutos; `PAYMENT_SIMULATE=fail` fuerza `FAILED`, muestra «Pago fallido, intenta de nuevo», conserva el carrito y no crea `Order`. Deja `REQ-PAYMENT-05` (`payNow`, `PENDING → PAID` y creación atómica de la orden) para el Módulo 11. No conectes pasarela real.»
- **Decisión nueva:** se introduce la pantalla intermedia y el intento de pago antes de que exista ninguna orden.
- **Comprobación:** `REQ-PAYMENT-01..04`, `06`, dos métodos simulados, total recalculado, `reference` opaca, fallo configurable, `REQ-PAYMENT-05` postergado.

### 3.11 `07-ordenes.md` (Módulo 11)

- **Contexto:** PRD + pagos + carrito + disponibilidad + modelo de datos + ticket del `T-transversal.md`.
- **Prompt:** «Redacta el gist de órdenes (`REQ-ORDER-01..07`) y reúne aquí las piezas que dependían de la orden: `REQ-PAYMENT-05`, `REQ-AVAIL-03` y `REQ-CART-06`. Define `OrderSchema` con los mensajes literales «Tu Nombre es Obligatorio» y «Hay errores en la orden», un toast por cada error y éxito solo tras la respuesta del servidor. Describe `payNow` + `createOrder` en una sola transacción: consumir la `reference` (`PENDING → PAID`), validar disponibilidad y stock, recalcular el total frente a `Payment.amount`, descontar stock, crear `Order` + `OrderProducts` y asignar `ticketNumber` `DDMM-001` (8 caracteres) con `UNIQUE (serviceDay, ticketNumber)` y reintento ante colisión; ante indisponibilidad, revertir todo y mostrar «El producto {name} ya no está disponible». Especifica la pantalla de ticket (`Ticket #DDMM-` + 3 dígitos grandes y ámbar, «Conserva este número para recoger tu pedido», retorno a `/` tras 8 s) y el estado inicial pendiente, sin `Order.userId` ni historial por usuario.»
- **Decisión nueva:** pago, orden, stock y ticket nacen juntos o no nacen; el ticket corto sustituye al identificador largo.
- **Comprobación:** `REQ-ORDER-01..07` + `REQ-PAYMENT-05` + `REQ-AVAIL-03` + `REQ-CART-06`, transacción única, idempotencia, `DDMM-001`, jerarquía ámbar, 8 s, sin `Order.userId`.

### 3.12 `08-cocina.md` (Módulo 12)

- **Contexto:** PRD + órdenes + autenticación + `T-transversal.md` (§13, §14, §15).
- **Prompt:** «Redacta el gist de cocina (`REQ-KITCHEN-01..06`) con el `PRD.md`, las órdenes pendientes y el inventario de componentes. Describe el layout `/admin` con `AdminSidebar` (Logo, `NAVEGACIÓN`, enlaces activos `bg-amber-400`, «Ver Quiosco» en pestaña nueva, `Categorías`/`Usuarios` solo `ADMIN`, nombre/rol y «Cerrar sesión»), `/admin/orders` con polling de 1000 ms, «Cargando...», «Administrar Ordenes», «No hay ordenes Pendientes» y grid de `OrderCard` («Cliente:», «Productos Ordenados:», «Total a Pagar:», «Marcar Orden Completada»), `GET /admin/orders/api` protegido y sin caché con los productos completos, `completeOrder` idempotente que fija `orderReadyAt` una sola vez, y `/admin/orders/history` con listas y entregadas. No cambies la vista pública del cliente.»
- **Decisión nueva:** la cocina trabaja sobre una lista viva de pendientes y conserva el rastro en un historial separado.
- **Comprobación:** `REQ-KITCHEN-01..06`, layout y roles, polling 1 s, `OrderCard`, `401` sin sesión, `completeOrder` idempotente, historial.

### 3.13 `09-entrega.md` (Módulo 13)

- **Contexto:** PRD + cocina + ticket del `T-transversal.md`.
- **Prompt:** «Redacta el gist de entrega (`REQ-DELIVERY-01..05`) con el `PRD.md`, la cocina y la jerarquía visual del ticket. Describe `/orders` público con polling de 1000 ms, «Ordenes Listas», `Logo`, «Cargando...», grid `grid-cols-2 gap-5 max-w-5xl mx-auto mt-10`, «No hay ordenes listas» y `LatestOrderItem` con `Ticket #DDMM-` (`text-xl font-bold text-slate-600`) + 3 dígitos (`text-4xl font-black text-amber-500`), «Cliente:» y lista de productos, sin botones de entrega. `GET /orders/api` sin caché devuelve el top 5 de órdenes con `orderReadyAt != null` y `deliveredAt = null`, ordenadas por `orderReadyAt` descendente. `deliverOrder` (`ADMIN`/`COCINA`) valida `order_id > 0` con «Hay errores» y fija `deliveredAt` solo si la orden ya estaba lista y no entregada; el botón «Marcar Orden Entregada» vive solo en `/admin/orders/history`. Cierra con `PENDING → READY → DELIVERED`, sin retroceso.»
- **Decisión nueva:** el tablero público muestra máximo cinco pedidos listos y el último gesto del personal cierra el ciclo.
- **Comprobación:** `REQ-DELIVERY-01..05`, top 5 desc, jerarquía del ticket, sin botones en `LatestOrderItem`, `deliverOrder` protegido e idempotente, transiciones sin retroceso.

---

## 4. Cómo usar esto al grabar

Antes de abrir cada gist, una píldora de **~30 segundos** en el guion con tres frases:

1. **Qué pide el PRD** para esta parte.
2. **Qué decisión fijamos** y por qué (la del registro).
3. **Con ese contexto, un prompt genera el gist**; el prompt completo y la lista de comprobación están en este apéndice.

No se muestra el apéndice al alumno durante el curso: se menciona al final si se quiere cerrar la retrospectiva con la prueba de que los requisitos se construyeron, no se recibieron.
