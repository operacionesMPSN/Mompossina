---
name: "sincroniza-shopify-odoo"
description: "Sincroniza los pedidos de la tienda web de Mompossina (Shopify, incluido el marketplace Falabella) con Ventas de Odoo vía Floox (cuenta mompossina-prod). Carga solo pedidos pagados posteriores al corte de World Office (#35781), crea referencias y clientes con su cédula/NIT y datos DIAN (sin documento → CUANTIAS MENORES), crea la orden de venta completa, factura desde la orden en el diario FACV (Falabella: factura a nombre del comprador, con la cédula del campo DOCUMENT ID, sin pago), registra el pago en el diario de la pasarela, lo comprueba contra Shopify y lo concilia con el extracto. No envía a la DIAN: eso lo hace enviar-factura-dian. Usar cuando digan \"sincroniza Shopify con Odoo\", \"carga las ventas de la web en Odoo\", \"sube los pedidos nuevos de Shopify\", \"actualiza desde el último pedido\" o en la tarea programada de sincronización de ventas web."
---

# Sincroniza Shopify → Odoo (Ventas) — Mompossina

Objetivo: dejar la app de Ventas del Odoo de **Mompossina Swimwear S.A.S.** al día
con la tienda web en Shopify. Eso significa:

- Cargar **todos los pedidos pagados que falten**: los posteriores al último `#`
  en Odoo y los huecos ≥ #35782.
- Facturarlos **desde la orden de venta** en el diario de factura electrónica **FACV**.
- Registrar el pago en el diario de la pasarela por la que entró.
- **Comprobar y conciliar** ese pago contra Shopify y el extracto de la pasarela.
- Entregar un informe corto.

**No envía nada a la DIAN ni manda correos.** Las facturas quedan contabilizadas
en FACV y se envían después con `enviar-factura-dian`. La corrida termina cuando
cada factura queda conciliada (`paid`) o aparece en el informe con su motivo.

**Archivos de referencia.** Se leen solo cuando hacen falta:
- `references/conciliacion.md`: detalle del paso 8.2 (extractos). Se lee solo si
  algún cobro tiene línea de extracto para conciliar.
- `references/correcciones-y-odoo19.md`: cómo corregir una orden ya facturada y
  las particularidades de Odoo 19. Se lee ante un error o una corrección.
- `references/historico.md`: decisiones anteriores e inconsistencias de World
  Office que **no se tocan**. Se lee solo si alguien pregunta por ellas.

## Alcance y reglas que mandan

Todo lo que entra a la tienda Shopify:
- **Tienda online** (`app = Online Store`): Mercado Pago, Addi.
- **Pedidos borrador** (`app = Draft Orders`, pasarela `manual`): ventas por
  WhatsApp, showroom o eventos registradas en Shopify.
- **Marketplace Falabella** (`app = Falabella`): orden sí; factura sí, **a nombre del
  comprador**; pago no (hasta que Mariana lo defina).

Fuera de alcance: lo que no pasa por Shopify, es decir, mayoristas nacionales e
internacionales y eventos facturados aparte. Eso es de Camila.

> **Corte World Office (Operaciones, 2026-11-27).** Hasta el pedido **#35781**
> todo se facturó y se envió a la DIAN desde World Office. En Odoo se carga solo
> desde **#35782**. Un pedido ≤ #35781 no se carga, no se factura y no se toca,
> aunque falte en Odoo.

> **Falabella: se factura a cada comprador (Operaciones, 2026-12-04).**
> Falabella.com es proveedor, no cliente. Un pedido es de Falabella si
> `app.name == "Falabella"` o si el email es `@falabella-noreply.com`.
> Shopify trae los datos del comprador en `customAttributes`:
> `DOCUMENT ID` (cédula), `DOCUMENT TYPE` ("Factura persona natural"), y en
> `billingAddress` el nombre y la dirección. **No trae email ni teléfono.**
> Con esos pedidos:
> - Se crea (o reutiliza, buscando por `vat`) el cliente con el `DOCUMENT ID`,
>   tipo `5` CC, nombre y dirección de `billingAddress`, `city_id`, `state_id`,
>   obligaciones `[2]` y régimen `"49"` (paso 4). Sin email.
> - La orden va con `partner_id = 4390` (canal) y
>   **`partner_invoice_id` = el comprador**. Así la factura sale al comprador.
> - Se factura en FACV como cualquier pedido (paso 7), **sin pago**: la
>   factura queda abierta hasta que Mariana defina cómo se registra la
>   liquidación de Falabella (diario `32` FALA).
> - **Nunca** se publica una factura a FALABELLA.COM SAS (4390). Si aparece
>   un borrador a 4390, se le cambia `partner_id` al comprador (y
>   `partner_invoice_id` en la orden) antes de publicarlo.
> - Si `DOCUMENT ID` falta o no es válido (regla 4.1), va a CUANTIAS MENORES.
> - FACV81 (#35771, anterior al corte) no se toca: es de Mariana.

> **Regla estructural.** La factura de venta **nace de la orden de venta**.
> Nunca se crea una factura a mano ni se le agrega una línea a mano: eso rompe
> el vínculo `sale.order.line ↔ account.move.line` y deja el pedido eternamente
> "por facturar".

## Dueños y permisos

| Tema | Quién decide |
|---|---|
| Precios, listas de precios, TRM | Mauricio (Comité de precios) |
| Pagos, diarios de cobro, extractos, cuenta de comisión | Mariana prepara · Natalia aprueba |
| Inventario y despachos (Melonn) | Greisy |
| Cartera, clientes y marketplace Falabella | Camila |
| Tienda Shopify, descuentos web | Verónica |

- **Corrida manual (con alguien en el chat):** antes de escribir en Odoo, muestra
  un resumen de lo que vas a cargar y espera un **"sí" explícito**. El resumen
  incluye rango de `#`, cantidad, total, desglose por pasarela y productos y
  clientes nuevos.
- **Tarea programada:** la autorización es la que se dio al crear la tarea. Lo
  que se salga de lo normal **no se carga** y va al informe: total que no
  cuadra, cobro menor al total, pasarela desconocida, pedido ambiguo o documento
  que no encaja.
- El skill **sí crea** productos y clientes nuevos (pasos 4 y 5). **No cambia**
  precios ni productos existentes, ni configuración de Odoo o Shopify.
- **No toca** entregas ni inventario (Melonn/Greisy). **No borra ni cancela**
  nada existente.

## Modo ahorro (siempre)

- Pide a Floox y a Shopify **solo los campos que vas a usar**. Guarda las
  respuestas grandes en el scratchpad y procésalas con `jq` o `python3`; no las
  imprimas completas.
- **Llamadas a Floox de a una**, porque Odoo responde `429` si van en paralelo.
  Ante un 429, espera y reintenta la misma llamada. Sí se puede agrupar en una
  sola llamada:
  - crear clientes, con `res.partner create` y una lista;
  - crear órdenes, con `sale.order create` y una lista;
  - `action_confirm` con todos los ids;
  - restaurar `date_order` e `invoice_date`;
  - facturar todo el lote en un solo asistente con `consolidated_billing = false`;
  - `action_post` con los ids ya verificados;
  - pagos agrupados por diario y fecha de cobro;
  - las verificaciones, con un solo `search_read` por modelo para todo el lote.
- **Paquete de aprobaciones (Operaciones, 2026-12-04).** Cada llamada a Floox
  le pide aprobación a la persona. Meta: **una llamada por tipo de operación
  para todo el lote**, nunca una por registro cuando se puede agrupar:
  - `create_record` con lista (productos, clientes, órdenes) en **una** llamada.
    Floox responde *"Output validation error: [ids] is not of type
    'integer'"*: **no es un error**, los registros sí se crearon y los ids
    vienen en el mensaje.
  - `update_record` con varios ids cuando el valor es el mismo (fechas por día,
    obligaciones de clientes).
  - Solo van de a una las escrituras con valor distinto por registro
    (`date_order` tras confirmar, `partner_invoice_id` por comprador). Hazlas
    seguidas, sin lecturas intermedias.
  - Un solo `search_read` previo por modelo (productos por SKU, clientes por
    `vat`/email, ciudades) para todo el lote.
  - Pide **un solo "sí"** con el resumen completo (carga + facturación + envío
    DIAN si se pidió en el mismo mensaje). No vuelvas a preguntar a mitad de
    camino salvo una decisión nueva.
- Shopify: `Customer.email`/`Customer.phone` están deprecados; usa
  `order.email`/`order.phone`.

  El detalle está en el paso 7.
- **Día sin pedidos:** si no hay pedidos pagados nuevos ni huecos ≥ #35782, haz
  solo el cierre 8.3 y termina con un informe de 3 líneas.
- **Solo los lunes** (o cuando una llamada falle por un ID): revalidar la ficha
  del paso 1 y hacer el barrido de la base del paso 9.4.
- Cargas grandes (cientos de pedidos): trabaja **por lotes de unos 50**. Cada
  lote sigue este orden: clientes → productos → SO → confirmar → facturar →
  pagar → verificar.
- **Reinicio a mitad de camino:** antes de seguir, lee el estado real en Odoo
  (órdenes, facturas y pagos de esta corrida) y continúa desde ahí sin duplicar
  nada. Si `action_confirm` ya se hizo, la orden quedó con la fecha de la
  corrida: restáurala.

---

## Paso 0 — Conexión (OBLIGATORIO)

`mcp__Floox__list_accounts` → buscar `label = "mompossina-prod"` (antes se
llamaba `mompossina`). Valores esperados:

- `account = mompossina-prod`
- `odoo_url = https://mompossina.odoo.com`
- `odoo_db = mompossina`
- `org` = el `org_slug` que devuelva `list_accounts`. Va en todas las llamadas
  de Floox junto con `account`.

Si aparece más de una cuenta (`-pruebas`, `-staging`) en una corrida manual,
confirma cuál usar antes de escribir.

Shopify se consulta con el conector de la sesión, usando `graphql_query` sobre
`orders` con:
- `query:"created_at:>=… created_at:<…"` o `query:"name:>=#35782"`;
- `sortKey:CREATED_AT`;
- máximo 100 por página, con paginación por `endCursor`.

**Modo desatendido: aborta sin escribir nada** y deja el motivo en el informe si:
- la cuenta `mompossina` no aparece;
- hay ambigüedad entre producción y pruebas;
- el conector de Shopify no está o no es la tienda de Mompossina.

## Paso 1 — Ficha de configuración

Ficha verificada el 2026-11-25 (Odoo SaaS 19). Se revalida con `search_read`
solo los lunes o ante un error de ID.

| Parámetro | Valor |
|---|---|
| Compañía | `company_id = 1` · moneda COP (`currency_id = 8`) · `America/Bogota` |
| Usuario API | `create_uid = 2`: así se reconocen los registros que crea este skill |
| Equipo / lista / bodega | `team_id = 1` · `pricelist_id = 1` (PVP Nacional COP) · `warehouse_id = 1` (Mompossina, `WH`). Las otras bodegas (Dulce Menta, Falabella, Wanitta, Cristalina Florida) son de mayoristas o consignación y **nunca** se usan aquí |
| Diario de facturas | `journal_id = 25` **FACV** (factura electrónica). Se fija en la SO. Para pedidos nuevos, nunca `journal_id = 8` *Sales* (`INV/…`). Notas crédito: **NCFV** (`journal_id = 33`) |
| Impuesto | `tax_id = 55`, IVA 19 % **incluido**: `price_unit` = precio de Shopify tal cual |
| Envío / descuento | `646` [ENVIO] · `647` [DESCUENTO], con `price_unit` negativo |
| Tarjeta regalo | `57` [BONO-200], servicio **sin IVA** |
| Sin SKU / segundas | `2113` [GEN-ARTICULO-PERSONALIZADO] · `2112` [GEN-SEGUNDAS] |
| Sin identificación | `partner_id = 4252` CUANTIAS MENORES (NIT 222222222-7), con datos DIAN completos. Ya **no** se usa 4478 |
| Falabella marketplace | `partner_id = 4390` FALABELLA.COM SAS: solo en la orden, **nunca** se le factura. **No** usar 4383, que es el mayorista |
| Datos DIAN del cliente | `city_id` (Bogotá = "Bogotá D.C." id 150, Sabaneta id 87), `state_id`, `l10n_co_edi_obligation_type_ids = [[6,0,[2]]]` (R-99-PN), `l10n_co_edi_fiscal_regimen = "49"` |
| Tipos de documento | `5` CC · `4` NIT · `9` CE · `3` Cédula extranjera · `2` Passport · `10` PEP · `13` PPT |
| Cuenta de comisión de pasarelas | **PENDIENTE (Mariana)** |

**Diario de cobro por pasarela.** El diario sale de `paymentGatewayNames`. El
monto y la fecha salen de `transactions` con `kind` SALE/CAPTURE y
`status SUCCESS`.

| Pasarela (`gateway`) | Diario |
|---|---|
| Cualquier "Mercado Pago" | `17` MPAG |
| `Addi Payment` | `23` ADDI |
| `manual` (pedidos borrador) | `30` SHMN |
| App Falabella (gateway `""`) | **sin pago** por ahora. Cuando se defina: `32` FALA |
| Sin pasarela y total 0 | sin pago (la factura queda pagada sola) |
| Sin pasarela, total > 0 y no es Falabella | `31` SHSP. Va al informe |
| Otra (p. ej. `gift_card`) | **sin pago**: factura contabilizada sin pago y se reporta a Mariana |

- **Dos pasarelas:** un pago por cada transacción exitosa, cada uno con su
  monto y su diario.
- **Nunca** se usan diarios de bancos o de caja, ni un solo diario para toda la
  corrida.

## Paso 2 — Punto de partida y huecos

1. Lee solo las referencias desde el corte:
   ```
   search_read sale.order domain=[["client_order_ref",">=","#35782"]] fields=client_order_ref limit=0
   ```
2. El mayor `#` es el punto de partida: se carga todo lo posterior.
3. **Huecos ≥ #35782:** se contrastan con Shopify. Los pagados (regla del
   paso 3) se cargan primero, en orden. Los demás se anotan.
4. Antes de crear cada pedido, comprueba que su `#` no exista ya. Verifícalo
   siempre contra la base, no contra la memoria de corridas anteriores.

## Paso 3 — Traer los pedidos de Shopify

Campos por pedido:
- `name`, `createdAt`, `displayFinancialStatus`, `totalOutstandingSet`,
  `cancelledAt`, `app { name }`, `sourceName`, `paymentGatewayNames`.
- `transactions`: gateway, kind, status, monto, `processedAt`, `paymentId`.
- Cliente: nombre, email y teléfono.
- `billingAddress { company countryCodeV2 firstName lastName address1 address2 city province provinceCode phone }`
  y `shippingAddress { company address1 address2 city province countryCodeV2 }`.
- `customAttributes { key value }` (Falabella: `DOCUMENT ID`, `DOCUMENT TYPE`).
- `lineItems`: title, variantTitle, sku, quantity, precio unitario original y
  descuentos de la línea.
- Líneas de envío, descuentos del pedido y `totalPriceSet`.

> **La cédula/NIT viene en `billingAddress.company`**: el checkout usa el campo
> "Empresa" para el documento. Si viene vacío, usa `shippingAddress.company`. Si
> tampoco trae, el pedido no tiene identificación.

**Se carga solo si se cumplen las tres:**
- `displayFinancialStatus` = `PAID` (o `PARTIALLY_REFUNDED`);
- `totalOutstandingSet` = 0;
- al menos una transacción SALE/CAPTURE con `SUCCESS`. Una transacción
  `PENDING` no cuenta.

**Total 0** (regalos, influenciadoras, cambios): se carga igual, con su línea de
descuento y sin pago.

**No se cargan y van al informe:** `PENDING`, `AUTHORIZED`, `PARTIALLY_PAID`,
`EXPIRED`, `REFUNDED`, `VOIDED` y cancelados.

## Paso 4 — Resolver el cliente

**Falabella:** el documento sale de `customAttributes["DOCUMENT ID"]` y se
resuelve como cualquier cliente (4.1–4.2), sin email. La orden va a
`partner_id = 4390` con `partner_invoice_id` = comprador. En `note`: "Falabella
marketplace - comprador: <nombre> - CC <doc> - orden Falabella <n>" (el `<n>`
del email `order-988-<n>@…`).

**Facturación a nombre del cliente vs. envío:** si la dirección de facturación
es de otro país pero la de envío es de Colombia, la ciudad DIAN se toma de la
dirección de envío.

### 4.1 Clasificar el documento

Quita espacios, puntos y comas. Si el documento de facturación y el de envío
son distintos, manda el de facturación.

| Lo que viene | Tipo | `vat` |
|---|---|---|
| Solo dígitos, de 6 a 10 | `5` CC | los dígitos |
| NIT con guion y DV (`900979640-0`), o 9 dígitos que empiezan por 8 o 9 en un pedido de empresa | `4` NIT | con DV. **No** calcules un DV que no venga |
| Letras y dígitos | `2` Passport | tal cual, en mayúsculas |
| Dirección en otro país (`countryCodeV2 != "CO"`) | según el formato; si no es claro, `2` | tal cual |
| Vacío, "0", menos de 6 dígitos, todos iguales, o texto que no es documento | — | **sin identificación → 4.3** |

Ante un formato que no encaja, **no adivines**: trátalo como sin identificación
y anota en el informe el valor que vino.

### 4.2 Pedido con identificación

1. Busca por `vat`. Para NIT busca también sin el DV: `["vat","=like","900979640%"]`.
2. Si no aparece, busca por email (`=ilike`).

Según lo que encuentres:
- **Match por documento:** reutiliza el cliente.
- **Match por email, mismo nombre y sin `vat`** (o con uno genérico
  `222222222…`): completa `vat` y el tipo de documento. Es la única edición
  permitida sobre un cliente existente: llenar un dato vacío, nunca reemplazarlo.
- **Match por email, pero el nombre de facturación es otra persona, o trae otro
  documento:** crea un cliente nuevo con el nombre y el documento de
  facturación, y anótalo.
- **Match por nombre con email y teléfono distintos:** es otra persona. Crea un
  cliente nuevo.
- **Sin match:** crea el cliente con `create_record res.partner` y estos datos:
  - `name`, `email`, `phone`;
  - `vat`, `l10n_latam_identification_type_id`;
  - `is_company`: true solo si es NIT;
  - `street`: address1 + address2; `city`; `country_id`;
  - `city_id`, `state_id`;
  - `l10n_co_edi_obligation_type_ids = [[6,0,[2]]]`;
  - `l10n_co_edi_fiscal_regimen = "49"`.

  Solo datos que vengan en Shopify; nada inventado.
- **Ciudad (`city_id`):** búscala en `res.city` de Colombia, comparando en
  mayúsculas y sin tildes. Equivalencias: Bogotá = "Bogotá D.C." (150),
  Cartagena = CARTAGENA DE INDIAS, El Retiro = RETIRO. Si el nombre existe en
  dos departamentos (p. ej. ARMENIA), decide con `province`; si no se puede,
  trátala como no encontrada. `state_id` es el departamento de esa ciudad.
- **Ciudad no encontrada:** crea el cliente igual, pero su factura queda **en
  borrador** con el motivo *"falta dato DIAN del cliente"*.
- En clientes existentes, llena ciudad, departamento, obligaciones y régimen
  solo si están vacíos.
- Si Odoo rechaza el documento, **no lo corrijas**: el pedido va a 4.3 y al
  informe.

### 4.3 Sin identificación → CUANTIAS MENORES

- El pedido va a `partner_id = 4252` y **no** se crea cliente.
- En `note`: nombre, email y teléfono tal como vienen.
- Va al informe (`#` y total) para Camila.

## Paso 5 — Mapear las prendas

El SKU tiene la forma `34TSH20/LAT-M` y en Odoo vive en `product.product.default_code`.

1. Busca por SKU.
2. Si no aparece, busca por nombre (`ilike`) y talla. **La talla manda**, no el
   precio.
3. Si sigue sin aparecer, **crea el producto**:
   ```
   create_record product.template values = {
     "name": "<TÍTULO EN MAYÚSCULAS> - <TALLA>",   // sin " - TALLA" si es UN
     "default_code": "<SKU>", "type": "consu", "is_storable": true, "sale_ok": true,
     "list_price": <precio de lista en Shopify>, "taxes_id": [[6,0,[55]]],
     "categ_id": <4 prendas · 9 accesorios>, "invoice_policy": "order" }
   ```
   Después lee el `product.product` resultante. El costo queda en 0 y se
   reporta a Greisy y Mauricio.

Casos especiales:
- **No** modifiques productos existentes, aunque Shopify muestre otro precio.
  La diferencia se reporta a Mauricio.
- **Línea sin SKU** (pedidos borrador): si es "SEGUNDAS" va a `2112`; cualquier
  otra va a `2113`. El `name` de la línea es el título de Shopify.
- **Tarjeta regalo:** va a `57`, sin IVA, con el valor cobrado.

## Paso 6 — Crear y confirmar la sale.order COMPLETA

```
create_record sale.order values = {
  "partner_id": <id>, "team_id": 1, "client_order_ref": "#NNNNN",
  "date_order": "<createdAt UTC 'YYYY-MM-DD HH:MM:SS'>",
  "pricelist_id": 1, "company_id": 1, "warehouse_id": 1, "journal_id": 25,
  "note": "<Falabella o cuantías menores: datos del comprador>",
  "order_line": [
    [0,0,{"product_id": <prenda>, "product_uom_qty": <qty>, "price_unit": <precio original>}],
    [0,0,{"product_id": 646, "product_uom_qty": 1, "price_unit": <envío>}],
    [0,0,{"product_id": 647, "product_uom_qty": 1, "price_unit": -<descuento>}] ] }
```

- El precio de cada prenda es el **original**, sin descuento.
- Va una línea 647 **por cada descuento**: una por cada prenda con descuento
  propio y una por cada cupón.
- Omite el envío y el descuento si valen 0. El IVA lo aplica Odoo.
- **`amount_total` debe ser igual al total de Shopify**, con tolerancia 0. Si
  no cuadra, **no confirmes**: borra el borrador que creaste y reporta el pedido.
- Confirma con `execute_method sale.order action_confirm`.
- ⚠️ **`action_confirm` cambia `date_order` a hoy.** Restaura la fecha de cada
  SO y vuelve a leerla para comprobarla.
- La entrega que se crea al confirmar **no se valida ni se toca**.

## Paso 7 — Facturar desde la orden y registrar el pago

Las órdenes de **Falabella** se facturan en el mismo lote (salen al
comprador por `partner_invoice_id`), pero **no** se les registra pago.

**Antes de publicar, revisa líneas en $0** con un solo `search_read
account.move.line domain=[["move_id","in",[ids]],["display_type","=","product"],["price_unit","=",0]]`.
Una factura con una línea de producto en $0 (obsequio) la rechaza la DIAN
(FAW01: falta el valor de referencia). Déjala en borrador y repórtala a
Mauricio (valor de referencia) y Mariana. Así se rechazaron FACV301, FACV332 y
FACV348 el 2026-12-04.

1. **Facturar el lote en un solo asistente, con una factura por orden.**
   Con `consolidated_billing = false`, Odoo crea una factura por cada orden,
   aunque varias sean del mismo cliente (p. ej. CUANTIAS MENORES).
   ```
   execute_method sale.advance.payment.inv create
     args   = [{"advance_payment_method":"delivered","consolidated_billing":false,"sale_order_ids":[[6,0,[<so_ids del lote>]]]}]
     kwargs = {"context":{"active_model":"sale.order","active_ids":[<so_ids>],"active_id":<primer so_id>}}
   execute_method sale.advance.payment.inv create_invoices args=[[wizard_id]]
   ```
   - "cannot marshal None" **no es un error**: las facturas sí se crearon.
   - **Verificación obligatoria, con un solo `search_read`:**
     ```
     search_read account.move domain=[["invoice_origin","in",[<nombres S0xxxx del lote>]]]
       fields=id,name,invoice_origin,journal_id,partner_id,amount_total,state
     ```
     Debe haber **exactamente una factura por SO**, y ningún `invoice_origin`
     puede traer dos órdenes (p. ej. "S01100, S01101").
   - Si alguna factura junta dos órdenes, **no la publiques**: déjala en
     borrador y repórtala. Para los lotes siguientes de esa corrida, vuelve a un
     asistente por orden (`sale_order_ids = [[6,0,[so_id]]]`).
   - Si una SO quedó sin factura, reintenta solo esa SO con su propio asistente.
     Si sigue sin factura, repórtala.
   - **Prohibido** `create_record account.move` y agregar líneas a mano.
2. **Antes de publicar**, verifica:
   - `journal_id == 25`. Si está en otro diario y sigue en borrador, cámbialo a
     25. Si no se deja cambiar, no la publiques.
   - El cliente tiene `vat`, tipo de documento, `city_id`, `state_id` y
     obligaciones. Si falta algo, deja la factura en borrador y repórtala.
   - **Nunca** se publica una factura a 4390.

   Luego pon `invoice_date` (fecha del pedido en Bogotá) y ejecuta
   `action_post`. Ambos van en lote:
   - `invoice_date`: un `update_record` por cada fecha, con todos los ids de
     esa fecha.
   - `action_post`: una sola llamada con todos los ids verificados.

   Después, un solo `search_read` para comprobar que todas quedaron `posted`,
   que el nombre empieza por `FACV` y que `invoice_origin` es su SO.
   `action_post` **no envía a la DIAN**, y este skill **no** usa
   `account.move.send.wizard` ni manda correos.
3. **Pagos (total > 0), agrupados por diario y fecha de cobro.**

   **Caso normal** (una sola transacción `SUCCESS`, igual al total del
   pedido): junta en un asistente todas las facturas del mismo diario y la
   misma fecha de cobro (Bogotá). Con `group_payment = false`, Odoo crea un pago
   por factura, por su saldo.
   ```
   execute_method account.payment.register create
     args   = [{"journal_id": <diario>, "payment_date": "<fecha Bogotá>", "group_payment": false}]
     kwargs = {"context": {"active_model":"account.move","active_ids":[<inv_ids de ese diario y fecha>]}}
   execute_method account.payment.register action_create_payments args=[[wizard_id]]
   ```
   Los valores van como diccionario en `args`; en `kwargs` falla.

   **Caso aparte** (un asistente por factura, con `amount` explícito):
   - pedidos con dos o más transacciones exitosas: un pago por transacción;
   - pedidos con reembolso parcial;
   - pedidos cuyo monto cobrado no es igual al total de la factura.

   Resultado y verificación:
   - Resultado esperado: `payment_state = in_payment`. Pasa a `paid` solo al
     conciliar con el extracto (paso 8).
   - Verifica todo el lote con un solo `search_read` de `account.payment`
     (`journal_id`, `amount`, `date`, `reconciled_invoice_ids`) y compáralo
     contra Shopify (paso 8.1). Si un asistente creó un solo pago para varias
     facturas, **detente** y repórtalo.
   - La fecha del pago es la del cobro real, no la de la corrida.
4. **Total 0:** la factura queda `paid` sola.

## Paso 8 — Comprobación y conciliación

### 8.1 Comprobación contra Shopify (siempre, en todas las pasarelas)

Cada pago debe coincidir con su transacción `SUCCESS` de Shopify:
- el diario corresponde a la pasarela;
- `amount` es igual al monto de la transacción;
- `date` es igual a `processedAt` en fecha de Bogotá;
- el pago está conciliado con la factura FACV del pedido;
- `state = paid`.

En la factura: `amount_residual == 0` y `payment_state` en `in_payment` o
`paid`. Ante cualquier diferencia, no concilies ese pedido y repórtalo. Guarda
el `paymentId`: es la llave de conciliación.

### 8.2 Conciliación con el extracto

**Primero, una sola consulta por diario:** la fecha de la última línea de
extracto importada (`account.bank.statement.line`, campo `date`, orden
descendente, `limit 1`).

- Si el cobro es **posterior** a esa fecha, marca la factura *"pendiente de
  extracto <diario>"* sin buscar línea por línea. Hoy MPAG llega al 31-oct;
  Addi, SHMN, SHSP y FALA no tienen extracto.
- Si **sí** hay extracto que cubra la fecha, lee `references/conciliacion.md` y
  sigue sus reglas: cruce por `ref == paymentId`, comisión, verificación y
  deshacer.
- **Nunca** crees líneas de extracto a mano. Cargarlas le toca a Mariana.

### 8.3 Cierre

```
search_read account.move
  domain=[["journal_id","=",25],["move_type","=","out_invoice"],["state","=","posted"],["payment_state","in",["not_paid","partial","in_payment"]]]
  fields=name,invoice_origin,amount_total,amount_residual,payment_state,invoice_date
```

En el informe se agrupan por motivo, con cantidad y total. Por ejemplo:
pendiente de extracto, falta cuenta de comisión, diferencia de monto o sin
pago. Las facturas de esta corrida van una por una. **Ninguna factura queda sin
motivo.**

## Paso 9 — Control de vínculo

1. Por cada SO de la corrida: `invoice_status == "invoiced"`, `invoice_ids` no
   vacío y `date_order` igual a la fecha de Shopify.
2. Las líneas de producto de cada factura deben tener `sale_line_ids`. Una
   línea huérfana se vincula con
   `update_record account.move.line ... {"sale_line_ids":[[6,0,[<so_line>]]]}`.
3. La suma de pagos por diario debe ser igual a la suma de transacciones de
   Shopify por pasarela.
4. **Barrido de la base (solo los lunes):** SO en `sale` con
   `invoice_status = "to invoice"` y líneas de factura de venta sin
   `sale_line_ids`. Se reporta en cantidades. Lo de otros canales y lo
   ≤ #35781 **no se toca**.

## Paso 11 — Informe corto (sin datos personales)

1. **Encabezado (1–2 líneas):** fecha y hora, cuenta Floox, rango de `#`
   cargado y huecos cargados.
2. **Totales:**
   - pedidos cargados;
   - facturas FACV publicadas;
   - pagos por diario frente a Shopify por pasarela (✓/✗);
   - conciliación por diario: cuántas `paid` y cuántas `in_payment`.
3. **Solo excepciones, cada una con su responsable:**
   - pedidos no cargados y por qué;
   - Falabella facturado al comprador y sin pago (`#`, FACV, total, n.º de
     orden Falabella) → Mariana (registro de la liquidación);
   - facturas en borrador por línea en $0 → Mauricio y Mariana;
   - facturas en borrador por dato DIAN;
   - productos creados (SKU, nombre, precio, categoría) → Greisy y Mauricio;
   - líneas con artículo genérico (2112/2113);
   - pedidos a CUANTIAS MENORES y documentos rechazados → Camila;
   - clientes creados o completados (solo la cantidad);
   - facturas abiertas por motivo (8.3);
   - barrido (lunes).
4. **FACV de esta corrida pendientes de enviar a la DIAN** con `enviar-factura-dian`.

Cifras en COP con separador de miles (`519.600`). Si alguien pide la tabla
pedido por pedido, guárdala como CSV en el scratchpad. Si piden el informe por
correo, muestra el borrador y espera un "sí".

## Reglas de oro

- Primero la cuenta `mompossina` en Floox. Ante una duda, **detente**: es mejor
  una corrida abortada que facturas mal hechas.
- Nada ≤ #35781. Solo pedidos pagados: `PAID`, saldo 0 y transacción `SUCCESS`.
- La SO se crea completa y su total es igual al de Shopify; si no, no se confirma.
- Una factura por orden, nacida de la orden, en FACV. Nunca se publica a 4390.
- Cliente con datos DIAN completos, o la factura queda en borrador. Sin
  documento válido, el pedido va a CUANTIAS MENORES (4252).
- Cada pago a su pasarela, con la fecha real del cobro. Pago registrado no
  significa terminado: falta comprobar y conciliar.
- Un `#` que ya está en `client_order_ref` no se vuelve a crear.
- Se crea lo que falta y no se cambia lo que existe. No se borra ni se cancela
  nada.
- No se envía a la DIAN ni se mandan correos.

## Pendientes por confirmar (no inventar mientras tanto)

1. **Pago de Falabella marketplace:** las facturas salen al comprador
   (definido 2026-12-04); falta definir cómo se registra el pago/liquidación
   (diario 32 FALA, comisión) (Mariana).
2. **Tarjetas regalo:** ¿diario 22 "Recibos bonos de regalo"? ¿Con qué diario
   se registra un pedido pagado con tarjeta regalo? (Mariana).
3. **Cuenta de comisión de pasarelas** (Mariana).
4. **Extractos de Addi, Falabella y Shopify manual** (Mariana).
