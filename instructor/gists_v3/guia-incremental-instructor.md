# Guía incremental — Solo instructor

> Este archivo **no se comparte con el alumno**. Reúne las decisiones cerradas, la visión general, el plan iterativo con mapeo OpenSpec y la trazabilidad original vs extensión.

> **Stack elegido para el curso:** Laravel Rust 0.x (backend en Rust sobre Axum/Tokio) + Inertia + React + TypeScript + Tailwind + Vite Plus, con Neon (PostgreSQL serverless). Versiones fijadas en `Cargo.lock` y `package-lock.json`.

---

# Datos de partida

**Especificación de requerimientos para construcción iterativa (compatible con OpenSpec)**

| Campo | Valor |
| --- | --- |
| Proyecto fuente analizado | `E:\Cursos\Udemy\Curso React TypeScript\20-quiosco-next` |
| Stack de referencia (solo informativo) | Next.js 14.1 App Router, React 18, TypeScript, Prisma 5 + PostgreSQL, Zustand, Zod, SWR, Tailwind, Cloudinary |
| Stack destino | **Libre** (a definir al iniciar la implementación; p. ej. Laravel, Rust, Django, NestJS, etc.) |
| ORM / motor de BD | **Libre**: este documento define entidades, atributos y relaciones, sin acoplarse a Prisma ni a ningún ORM |
| Moneda | **USD**, formato `en-US` (`Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' })`) |
| Idioma de interfaz | Español |
| Autenticación | **Solo para el personal**, con 2 roles: `ADMIN`, `COCINA`. El quiosco del cliente es público |
| Entrega | **Ciclo completo**: pendiente → lista → entregada |

> **Propósito:** este documento es la fuente de verdad para que un agente, usando **OpenSpec** (`openspec.dev`) junto con desarrollo iterativo, pueda construir un **clon idéntico en comportamiento, datos, textos, validaciones, rutas y presentación** al proyecto fuente, más los requisitos adicionales exigidos (autenticación/roles obligatorios, CRUD de categorías, disponibilidad de productos y cierre de entrega), en el framework que se decida en su momento.

---

## Cómo usar los gists con OpenSpec

Cada requisito tiene un **ID estable** (`REQ-<CAP>-<NN>`) y **escenarios Given / When / Then** verificables. Un agente puede convertirlos directamente en archivos `openspec/changes/<incremento>/specs/<capacidad>/spec.md` con la estructura `### Requirement: ...` / `#### Scenario: ...`.

| Capacidad OpenSpec | Sección PRD | ID de requisitos | Incremento iterativo |
| --- | --- | --- | --- |
| `auth` | §3 | `REQ-AUTH-01..09` | Incremento 1 |
| `categories` | §4 | `REQ-CAT-01..06` | Incremento 2 |
| `catalog` | §5 | `REQ-CATALOG-01..05` | Incremento 3 |
| `availability` | §6 | `REQ-AVAIL-01, 02, 04, 05` (`REQ-AVAIL-03` → `orders`) | Incremento 4 |
| `cart` | §7 | `REQ-CART-01..05, 07` + cláusula `addToOrder` de `REQ-AVAIL-02` (`REQ-CART-06` → `orders`) | Incremento 5 |
| `payments` | `06-payment.md` | `REQ-PAYMENT-01..04` y `06` público (`REQ-PAYMENT-05` → `orders`) | Incremento 6 (antes de `orders`) |
| `orders` | §8 | `REQ-ORDER-01..07` + `REQ-PAYMENT-05`, `REQ-AVAIL-03`, `REQ-CART-06` | Incremento 7 |
| `kitchen` | §9 | `REQ-KITCHEN-01..06` | Incremento 8 |
| `delivery` | §10 | `REQ-DELIVERY-01..05` | Incremento 9 |
| `product-admin` | §11 | `REQ-PROD-01..14` | Incremento 3B (posterior a `catalog`) |
| `data-model` | §12 | `REQ-DATA-01..09` | Incremento 0 (fundación) |

> **Sobre `REQ-UI-01..04`:** la tabla original del PRD citaba una capacidad `routes-and-ui` con esos IDs, pero nunca se definieron. Se **omiten** deliberadamente: §13, §14 y §16 son inventarios de referencia, no requisitos verificables con escenarios. Su contenido se reparte entre `T-transversal.md` (`REQ-TR-01..02`, rutas, componentes y textos literales), `00-convenciones-y-datos.md` (`REQ-TR-03..05`, assets, tokens y secretos) y los requisitos concretos de cada capacidad. No se inventan requisitos nuevos para rellenar esos IDs.

> **Decisión v2 sobre pagos:** se añade la capacidad `payments` antes de `orders` y `kitchen`. El pago es **simulado** (`PAYMENT_MODE=sandbox`) con dos métodos seleccionables (`TARJETA` / `EFECTIVO`), botón «Pagar ahora» y fallo configurable mediante `PAYMENT_SIMULATE=fail`. No se conecta pasarela real ni se guardan datos de tarjeta. La regla «sin pago confirmado no existe `Order`» se garantiza en el esquema (`Order.paymentId` NOT NULL + UNIQUE + FK RESTRICT) y se demuestra con pruebas de integración e idempotencia. **Reparto v3:** el Módulo 10 (`payments`) entrega `startPayment`, la pantalla intermedia y `PAYMENT_SIMULATE=fail`; el Módulo 11 (`orders`) completa `payNow` + `createOrder` en una sola transacción con `REQ-PAYMENT-05`, `REQ-AVAIL-03` y `REQ-CART-06`, para no implementar dos veces la creación de la orden ni exigir dependencias que aún no existen.
>
> **Decisión v3 sobre el quiosco público:** se elimina el rol `CLIENTE`. Solo `ADMIN` y `COCINA` se autentican; el cliente usa `/order/[category]`, `/payment`, `/orders` y `/orders/api` sin cuenta y recibe un `Ticket #{ticketNumber}` con formato fijo `DDMM-001` (8 caracteres, p. ej. `1512-001`, único por día con reintento ante colisión) como credencial de recogida; al mostrarse, los últimos tres dígitos (`001`) van en tamaño mayor y negrita ámbar frente al prefijo `Ticket #1512-` para lectura rápida. Desaparecen `Order.userId`, `Payment.userId`, `cliente@quiosco.local` y `SEED_CLIENTE_PASSWORD`; `REQ-ORDER-07` pasa a ser «Ticket de entrega». Los gists v3 están en `instructor/gists_v3/`; los v1 y v2 se conservan intactos.

**Convención de marcadores de trazabilidad:**

| Marca | Significado |
| --- | --- |
| `[ORIGINAL]` | Existe en el proyecto fuente: **replicar exactamente** para lograr clon idéntico. |
| `[EXTENSIÓN]` | No existe en el fuente; exigido por el usuario para completar el flujo. Debe añadirse **sin alterar** ningún comportamiento `[ORIGINAL]`. |
| `[DECISIÓN]` | El fuente tiene una errata, un defecto o una ambigüedad; se fija aquí el comportamiento acordado para el clon. |

---

## Decisiones cerradas

1. **Autenticación obligatoria** en todas las vistas y endpoints (incluido el quiosco del cliente). No existe modo público.
2. **Roles exactos del personal:** `ADMIN`, `COCINA` (§3.1). El cliente es público y no tiene rol ni cuenta.
3. **Sin Prisma:** el modelo de datos se expresa en términos lógicos (§12), implementable en cualquier motor/ORM.
4. **Moneda:** USD con formato `en-US` en toda la aplicación.
5. **Ciclo de entrega cerrado:** se añade `deliveredAt` para completar el flujo hasta "entrega del producto".
6. **Paridad literal del original:** se conservan textos, mensajes de validación (incluidas erratas), nombres de seed (incluidos duplicados y espacios finales), paleta y polling de 1000 ms. Ver §15 y Apéndice A.
7. **Framework destino:** se define al iniciar la implementación; no condiciona ningún requisito de este PRD.

---

## Visión general y flujo natural del sistema

### 1.1 Qué es el sistema
Quiosco digital / comanda de comida rápida con tres perspectivas sobre la misma operación:

1. **Cliente (público):** se acerca al quiosco sin iniciar sesión → elige categoría → ve productos → agrega al carrito "Mi Pedido" → ajusta cantidades → escribe su nombre → paga → recibe un ticket con el número de pedido → mira "Órdenes Listas" y presenta su ticket para recoger el producto.
2. **Cocina (`COCINA`):** consulta órdenes pendientes en tiempo casi real → prepara → marca "Orden Completada" → registra la entrega.
3. **Administrador (`ADMIN`):** todo lo anterior + CRUD de categorías + CRUD de productos + disponibilidad + gestión de usuarios y roles.

### 1.2 Flujo natural (secuencia canónica)

```
[1] AUTH        Login → sesión → autorización por rol
      ↓
[2] CATEGORÍAS  Catálogo de categorías (6 iniciales) + CRUD (ADMIN)
      ↓
[3] CATÁLOGO    /order/{slug} → tarjetas de productos por categoría
      ↓
[4] DISPONIBILIDAD  Solo productos disponibles pueden entrar al pedido
      ↓
[5] CARRITO     "Mi Pedido" → agregar / + / - / eliminar / subtotal / total
      ↓
[6] ORDEN       Nombre + Confirmar Pedido → Order + OrderProducts (pendiente)
      ↓
[7] PREPARACIÓN /admin/orders (polling 1 s) → Marcar Orden Completada (lista)
      ↓
[8] ENTREGA     /orders "Ordenes Listas" (polling 1 s) → deliverOrder (entregada)
```

> El módulo de **administración de productos (§11)** da soporte a los pasos 3 y 4: se implementa después de Categorías para poder poblar y mantener el catálogo, y está disponible antes de habilitar pedidos en el incremento iterativo correspondiente.

### 1.3 Glosario
| Término | Definición |
| --- | --- |
| Categoría | Agrupación de productos identificada por `slug` único (p. ej. `cafe`). |
| Producto | Artículo vendible con `name`, `price`, `image`, `categoryId`, `available`. |
| Orden / Pedido | Compra de un cliente con `name`, `total`, `date`, `status`, `orderReadyAt`, `deliveredAt`. |
| Ítem de orden | Relación `OrderProducts` entre una orden y un producto con `quantity`. |
| Orden pendiente | `status = false`. Visible en `/admin/orders`. |
| Orden lista | `status = true`, `orderReadyAt != null`, `deliveredAt = null`. Visible en `/orders`. |
| Orden entregada | `deliveredAt != null`. Fuera de las vistas activas; disponible en historial. |
| Mi Pedido | Carrito en memoria del cliente (`OrderItem[]`). |

---

## Plan iterativo y mapeo OpenSpec

> Desarrollo iterativo: cada incremento entrega funcionalidad usable y verificable, con `openspec validate` / `openspec archive` al cerrar. El incremento 0 es prerrequisito de todos.

| Incremento | Capacidad OpenSpec | Entregable | Depende de | Criterio de salida (DoD) |
| --- | --- | --- | --- | --- |
| 0 | `data-model` | Framework base, esquema §12, migraciones, seed idempotente (sin datos de negocio aún), assets, `formatCurrency`, `getImagePath`, layout, toasts | — | BD migra limpio; `/` redirige a `/order/cafe` con login; assets servibles |
| 1 | `auth` | `User`, `Session`, `Role`, `/login`, `/logout`, RBAC matrix, `/admin/users`, seed de 3 usuarios | 0 | Sin sesión → `/login` o `401`; `403` por rol insuficiente; contraseñas hasheadas; sin `passwordHash` en respuestas |
| 2 | `categories` | 6 categorías + `OrderSidebar` + `CategoryIcon` + `/admin/categories` | 1 | 6 categorías en orden exacto, iconos y resaltado activos; CRUD con slug único; borrado bloqueado con productos |
| 3A | `catalog` | `/order/[category]`, `ProductCard`, `AddProductButton`, seed de 59 productos | 2 | Grid exacto; 14/8/11/14/6/6 productos por categoría; precios USD |
| 3B | `product-admin` | `/admin/products`, paginación, búsqueda, alta, edición, `not-found`, `ImageUpload`, acciones | 2, 3A | Paginación de 10; búsqueda insensible; mensajes de validación literales; imagen conservada/presupuesta |
| 4 | `availability` | `available`, `unavailableReason`, `stock?`, toggle y bloqueo en quiosco/servidor | 3A, 3B | No disponible no entra al carrito ni a la orden; transacción revertida sin registros parciales |
| 5 | `cart` | Store `OrderItem[]`, `OrderSummary`, `ProductDetails`, límites 1..5 | 3A, 4 | Agregar/`/+/-`/eliminar/vaciar con subtotales correctos; textos exactos |
| 6 | `payments` | `Payment`, pantalla de pago, métodos simulados, «Pagar ahora», fallo configurable e idempotencia | 5, 0, 1 | Sin pago `PAID` no existe `Order`; pago fallido conserva carrito y no llega a cocina; un pago no genera dos órdenes |
| 7 | `orders` | `OrderSchema`, `createOrder` transaccional ligado a `Payment`, confirmación y toasts | 6, 5, 1 | Nombre vacío bloquea; orden válida pagada crea `Order` + `OrderProducts`, carrito vacío, toast de éxito |
| 8 | `kitchen` | Layout `/admin`, `AdminSidebar`/`AdminRoute`, `/admin/orders`, `/admin/orders/api`, `OrderCard`, `completeOrder`, historial | 7, 1 | Poll 1 s; solo órdenes pagadas visibles ≤ 2 s; completar fija `orderReadyAt` y la mueve a listas |
| 9 | `delivery` | `/orders`, `/orders/api`, `LatestOrderItem`, `deliveredAt`, `deliverOrder` | 8 | Poll 1 s; top 5 desc; entregar la retira de activas y la deja en historial |

### Definición de terminado (DoD) global
- Todos los requisitos `REQ-*` del incremento tienen escenarios Given/When/Then en `openspec/changes/<incremento>/specs/<capacidad>/spec.md`.
- `openspec validate <incremento> --strict` pasa.
- Recorrido E2E del flujo §1.2 ejecutable de principio a fin: cliente público + los 2 roles de personal.
- Ningún secreto del fuente en el repositorio; `.env.example` actualizado.
- Paridad verificada: textos (§15), validaciones (§15), colores/breakpoints/polling (§16), dataset (Apéndice A).

---

## Trazabilidad original vs extensión

| Capacidad | Fuente | Clon |
| --- | --- | --- |
| Autenticación y roles | ❌ No existe | ✅ Solo personal, 2 roles; cliente público con ticket (§3) |
| Categorías | Seed + sidebar de solo lectura | ✅ + CRUD/activo/orden (§4) |
| Catálogo por categoría | ✅ | ✅ Idéntico (§5) |
| Disponibilidad / stock | ❌ No existe | ✅ `available`, `unavailableReason`, `stock?` (§6) |
| Carrito en memoria | ✅ | ✅ Idéntico (§7) |
| Confirmar pedido | ✅ Server Action + Zod | ✅ + validación y transacción en servidor (§8) |
| Administrar órdenes pendientes | ✅ SWR 1 s | ✅ Idéntico (§9) |
| Marcar orden completada | ✅ `status`, `orderReadyAt` | ✅ Idéntico (§9) |
| "Órdenes Listas" | ✅ SWR 1 s, top 5 | ✅ Idéntico + excluye entregadas (§10) |
| Entrega cerrada | ❌ No existe | ✅ `deliveredAt` + `deliverOrder` (§10) |
| CRUD productos, búsqueda, paginación | ✅ | ✅ Idéntico + toggle disponibilidad (§11) |
| Subida de imágenes | ✅ Cloudinary `utgx56zx` | ✅ Equivalente configurable (§11.9) |
| ORM / motor de BD | Prisma + PostgreSQL | ✅ Independiente (§12) |
| Moneda | USD `en-US` | ✅ USD `en-US` (confirmado) |

---
