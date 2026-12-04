---
name: "enviar-factura-dian"
description: "Factura en Odoo (vía Floox, cuenta mompossina-prod) las órdenes de venta confirmadas que están pendientes de factura y envía a la DIAN (factura electrónica, diario FACV) todas las facturas contabilizadas que aún no han sido validadas, con correo al cliente cuando tiene email. Cubre todos los canales: web/Shopify, showroom, mayoristas y eventos. Revisa cliente, documento, diario y fechas antes de enviar; maneja facturas rechazadas, pendientes o con fallo de envío, y entrega un informe con CUFE y estado DIAN por factura. Usar cuando digan \"factura lo pendiente\", \"envía las facturas a la DIAN\", \"qué facturas faltan por enviar\", \"emite las facturas electrónicas\", \"hay pedidos sin facturar en Odoo\", \"revisa las rechazadas por la DIAN\", o en la tarea programada de facturación electrónica."
---

# Factura y envía a la DIAN — Mompossina

Objetivo: que en el Odoo de **Mompossina Swimwear S.A.S.** no quede ninguna
venta confirmada sin factura y ninguna factura electrónica sin validar ante la
DIAN. La corrida tiene dos partes:

1. **Facturar** las órdenes de venta confirmadas que están `por facturar`,
   siempre desde la orden y en el diario **FACV**.
2. **Enviar a la DIAN** cada factura FACV/NDFV contabilizada que no esté
   aceptada, y mandarle la factura al cliente por correo si tiene email.

Termina cuando cada factura tiene **CUFE y estado `Aceptada`**, o queda en el
informe con el motivo exacto y quién lo resuelve.

> **Por qué importa:** una factura contabilizada en Odoo pero sin validar ante
> la DIAN **no existe** para efectos tributarios: la factura electrónica solo se
> entiende expedida cuando la DIAN la valida y se entrega al comprador. Y lo
> que la DIAN valida ya no se puede editar: solo se corrige con nota crédito o
> débito. Por eso todo se revisa **antes** de enviar.

Esta skill **no crea** órdenes de venta, clientes ni productos (eso lo hace
`sincroniza-shopify-odoo` para la web, y Camila para mayoristas). Solo factura
lo que ya está confirmado y envía lo que ya está facturado.

---

## Dueños y permisos

| Tema | Quién decide |
|---|---|
| Facturación electrónica, rechazos DIAN, notas crédito/débito | Operaciones ordena (2026-11-27: no requiere aprobación adicional) · Mariana lleva la contabilidad |
| Pedidos de mayoristas, cartera, datos de clientes | Camila |
| Pedidos web y cancelaciones en Shopify | Verónica |
| Precios | Mauricio (Comité de precios) |
| Inventario y despachos | Greisy |

- **Corrida manual (con alguien en el chat):** antes de facturar o enviar
  **cualquier cosa**, muestra el resumen del paso 3 y espera un **"sí"
  explícito**. Enviar a la DIAN y mandar un correo al cliente no tiene vuelta
  atrás.
- **Tarea programada** (cuando se active, ver anexo): la autorización es la que
  se dio al crear la tarea. Todo lo que no pase las revisiones del paso 2 se
  deja **sin facturar y sin enviar**, y va al informe.

---

## Paso 0 — Conexión

```
mcp__Floox__list_accounts → label = "mompossina-prod"   (antes "mompossina")
```
- `account = mompossina-prod` · `odoo_url = https://mompossina.odoo.com` · `odoo_db = mompossina`
- `org` = el `org_slug` que devuelva `list_accounts`. Va en **todas** las
  llamadas junto con `account`.
- Si aparece más de una cuenta (pruebas/staging), **pregunta cuál** antes de
  escribir nada. En modo programado, aborta.

Llamadas a Floox **de a una** (Odoo Online responde `429` si van en paralelo;
ante un 429 espera y reintenta la misma). Pide solo los campos necesarios.

**Paquete de aprobaciones (Operaciones, 2026-12-04).** Cada llamada a Floox le
pide aprobación a la persona, así que la corrida completa debe caber en
**unas 6 llamadas**, todas en lote:
1. un `search_read` de facturas candidatas (2.C);
2. un `search_read account.move.line` de líneas en $0 de todas las candidatas;
3. `button_draft` + 4. `action_post` con todos los ids que necesiten
   recontabilizarse hoy (FAD09e);
5. crear el asistente de lote, leer su resumen y `action_send_and_print`;
6. un `search_read` final de estado DIAN + uno de `l10n_co_edi.document` solo
   para las rechazadas.
Pide **un solo "sí"** con el resumen del paso 3. Si la persona ya pidió en su
mensaje "factura y envía a la DIAN", ese pedido más el resumen mostrado antes
de escribir cuentan como la aprobación; no vuelvas a preguntar a mitad de la
corrida salvo una decisión nueva. La espera del procesamiento en segundo plano
se hace con un `sleep` en background, no con consultas repetidas.

**Shopify** (para revisar pedidos web): conector de Shopify, `graphql_query`.
Si no está disponible, los pedidos web pendientes de factura **no se facturan**
en esta corrida (se reportan); el envío a la DIAN de facturas ya hechas sí sigue.

---

## Paso 1 — Ficha de Mompossina

Verificada el **2026-11-27** (Odoo SaaS 19, módulo `l10n_co_edi` con envío
directo a la DIAN). Revalídala con `search_read` al inicio de cada corrida.

| Parámetro | Valor |
|---|---|
| Compañía | `company_id = 1` · MOMPOSSINA SWIMWEAR S.A.S. · NIT 901.490.160-1 · COP |
| Diario de facturas | `journal_id = 25` · **Factura electrónica FACV** · resolución DIAN 18764118802705 |
| Diario de notas débito | `journal_id = 28` · **NDFV** · misma resolución |
| Diario de notas crédito | `journal_id = 33` · **NCFV** · misma resolución y clave técnica (creado el 2026-11-27). **Toda nota crédito va aquí, nunca en FACV**: Odoo pone en el XML el código del diario como prefijo, y si el número no empieza igual la DIAN rechaza con **CAJ50** |
| Diarios que **no** van a la DIAN | `8` *Sales* (`INV`, sin resolución) · `22` *Recibos bonos de regalo* (`BONO`). Nunca se envían ni se facturan ventas nuevas ahí |
| Diarios de **pruebas** | `26` SETP y `27` NDSE (habilitación). **Nunca** se usan ni se envían |
| Plantilla de correo | `mail.template` id `51` · *Invoice (DIAN): Sending* (la pone el asistente sola) |
| Cliente sin identificación | `4252` CUANTIAS MENORES (NIT 222222222-7, sin email). Completado el 2026-11-27: dirección de Mompossina (Cra 36 # 10B-41 int. 201, El Poblado, Medellín, Antioquia, 050021), obligación **R-99-PN**, régimen **49 No aplica** |
| Falabella marketplace | `4390` FALABELLA.COM SAS (NIT 900499362-8, sin email) |
| **Corte World Office** | **#35781.** Hasta el pedido web #35781 todo se facturó y se envió a la DIAN desde **World Office**. En Odoo solo se factura y se envía de **#35782 en adelante**. Una factura de Odoo de un pedido ≤ #35781 es un **duplicado**: nunca se envía a la DIAN (ver anexo) |
| Factura de prueba | `FACV1` (id 1617), borrador de 1.000 a "Venta mostrador Shopify". **No contabilizar**: es una prueba. Reportarla hasta que Mariana decida qué hacer |

**Estado DIAN de la factura** — campo `l10n_co_edi_state` de `account.move`:

| Valor | Qué significa | Qué hace la skill |
|---|---|---|
| `false` (vacío) | Nunca se envió | Enviar (paso 5) |
| `invoice_accepted` | Aceptada, tiene CUFE | Nada. Está lista |
| `invoice_pending` | La DIAN la recibió y no ha respondido | Consultar estado (paso 6) |
| `invoice_sending_failed` | No llegó (red, certificado, servicio DIAN caído) | Reintentar **una** vez (paso 6) |
| `invoice_rejected` | La DIAN la rechazó | **No reenviar.** Leer el motivo e informar a Mariana (paso 6) |

> ⚠️ **Juzga por `l10n_co_edi_state` de la factura, no por el último documento.**
> `l10n_co_edi_document_ids` guarda cada interacción con la DIAN. FACV2 y FACV3
> tienen un documento posterior con estado `invoice_rejected` y mensaje *"EL
> CUFE o Factura consultada no tiene a la fecha eventos asociados"*: es una
> consulta de **eventos comerciales** (acuse, aceptación del comprador), no un
> rechazo. Las dos facturas siguen aceptadas.

Las notificaciones **FAJ43b** (nombre no coincide con el RUT), **RUT01** y
**FAK41** que vienen con "Procesado Correctamente" son **avisos**, no rechazos.
Se anotan en el informe y no se hace nada.

---

## Paso 2 — Inventario y revisión (solo lectura)

### 2.A Órdenes por facturar

```
search_read sale.order
  domain=[["state","=","sale"],["invoice_status","=","to invoice"]]
  fields=name,client_order_ref,partner_id,date_order,amount_total,journal_id,team_id,invoice_ids,order_line
  limit=0
```

Para cada orden:

1. **Pedido web** (`client_order_ref` empieza por `#`):
   - **Corte World Office:** si el número es **≤ #35781**, no se factura: ya
     está facturado en World Office. Se reporta como *"facturado en World
     Office"*.
   - **Pago aprobado y recibido** (regla de Operaciones, 2026-11-27). Consulta
     el pedido en Shopify (`orders(query:"name:#NNNNN")` → `displayFinancialStatus`,
     `cancelledAt`, `totalPriceSet`, `totalOutstandingSet`, `transactions {kind status amountSet}`).
     Solo se factura si se cumplen las tres:
     1. `displayFinancialStatus = PAID`,
     2. `totalOutstandingSet = 0`,
     3. al menos una transacción `SALE` o `CAPTURE` con `status = SUCCESS`.
     `PENDING` (p. ej. pago en efectivo o PSE de Mercado Pago sin confirmar),
     `AUTHORIZED`, `PARTIALLY_PAID` o una transacción `PENDING` → **no se
     factura**, se reporta como *"pendiente de pago en Shopify"* y se revisa en
     la siguiente corrida. El "En proceso de pago" de Odoo **no** es este caso:
     solo significa que el cobro aún no se cruzó con el extracto.
   - Cancelado, reembolsado (`REFUNDED`), anulado (`VOIDED`) o expirado → **no
     se factura**. Va al informe como *"cancelado en Shopify: cancelar la orden
     en Odoo"* para Verónica/Mariana. La skill **no cancela** la orden.
   - Total de Shopify ≠ `amount_total` → no se factura; se reporta.
   - *Hoy:* S00177–S00180 (#35241–#35244) están **canceladas en Shopify**. No
     se facturan.
   **Orden que no es web** (showroom, mayorista, evento): puede estar ya
   facturada en World Office. Mientras no haya corte definido para esos
   canales (anexo, pendiente 3), **no se factura** sin que quien corre la
   skill confirme expresamente esa orden.
2. **Cliente** (lee `vat`, `l10n_latam_identification_type_id`, `email`,
   `country_id`, `city`, `is_company` del `partner_id`): debe tener documento
   válido según la tabla de abajo. Si no lo tiene, **no se factura**: se reporta a
   Camila (mayoristas/showroom) para que complete el cliente. La skill no
   edita clientes.
3. **Líneas:** cada línea de producto con impuesto (el IVA 19 % es `tax_id 55`,
   salvo el bono de regalo, que no lleva IVA) y `amount_total > 0`, salvo
   pedidos de total 0 que vienen así a propósito (regalos, cambios).
4. **Diario de la orden:** si `journal_id` está vacío o es otro distinto de
   `25`, la factura se crea en FACV (paso 4). Nunca en `8` ni en `22`.

**Documento del cliente válido para la DIAN:**

| Caso | Válido si |
|---|---|
| Persona con cédula (`5`) | `vat` de 6 a 10 dígitos, no todos iguales |
| Empresa con NIT (`4`) | `vat` con dígito de verificación (`900499362-8`) |
| Extranjero (`2` Pasaporte, `9`/`3` cédula de extranjería, `10` PEP, `13` PPT) | `vat` no vacío |
| CUANTIAS MENORES (`4252`) | Siempre válido (consumidor final) |
| Tipo `1` "VAT" o `vat` vacío | **No válido** → no se factura |

Además del documento, Odoo **no genera el XML** si al cliente le falta
cualquiera de estos campos: `city_id` (ciudad DIAN), `state_id`
(departamento) y `l10n_co_edi_obligation_type_ids` (obligaciones; para
personas y consumidores finales **R-99-PN**, id `2`). El error sale como
*"Error(es) al momento de generar el adjunto UBL"*: no llega a la DIAN y la
factura queda sin estado. Revísalos antes de enviar. Si faltan, se reportan a
Camila; solo se completan si quien corre la skill lo autoriza en el chat.

### 2.B Facturas en borrador

```
search_read account.move
  domain=[["move_type","in",["out_invoice","out_refund"]],["state","=","draft"],["journal_id","in",[25,28,33]]]
  fields=name,journal_id,partner_id,invoice_origin,invoice_date,amount_total,create_date
```

- Borrador que nació de una orden (`invoice_origin` = `S0…`) de esta corrida o
  de una anterior → se contabiliza en el paso 4 si pasa las revisiones de 2.A.
- Borrador sin orden (`invoice_origin` vacío, p. ej. `FACV1`) → **no se toca**,
  se reporta. Una factura sin orden rompe el control de "por facturar".

### 2.C Facturas contabilizadas sin aceptar

```
search_read account.move
  domain=[["move_type","in",["out_invoice","out_refund"]],["journal_id","in",[25,28,33]],["state","=","posted"],
          ["l10n_co_edi_state","!=","invoice_accepted"]]
  fields=name,invoice_date,partner_id,amount_total,invoice_origin,l10n_co_edi_state,l10n_co_edi_type,l10n_co_edi_operation_type,l10n_co_edi_document_ids
  limit=0
```
*(Al 2026-11-27 eran 93 contabilizadas sin aceptar, pero **solo FACV93–FACV98** son posteriores al corte de World Office; FACV5–FACV91 son duplicados y no se envían.)*

Para cada una revisa, **antes** de enviar:
- **Falabella: la factura va al comprador** (Operaciones, 2026-12-04).
  Falabella marketplace es nuestro proveedor, no cliente. Las ventas del
  marketplace se facturan a nombre de cada comprador (cédula del campo
  `DOCUMENT ID` del pedido en Shopify; la orden lleva `partner_id = 4390` y
  `partner_invoice_id` = comprador). Esas facturas **sí se envían**, solo a la
  DIAN (Falabella no da el email del comprador) y quedan sin pago hasta que
  Mariana lo defina. Una factura a FALABELLA.COM SAS (`partner_id = 4390`)
  **nunca se envía**: si está en borrador, se le cambia el cliente al
  comprador; si ya está contabilizada (FACV81), se reporta a Mariana.
- **Líneas en $0 — revisión obligatoria en lote** antes de enviar:
  `search_read account.move.line domain=[["move_id","in",[ids]],["display_type","=","product"],["price_unit","=",0]] fields=move_id,name`.
  Toda factura que aparezca se saca del lote (FAW01). El 2026-12-04 FACV301,
  FACV332 y FACV348 se enviaron sin esta revisión y la DIAN las rechazó.
- **Corte World Office:** si la orden (`invoice_origin` → `client_order_ref`)
  es un pedido web **≤ #35781**, **no se envía nunca**: es un duplicado de una
  factura de World Office. Se reporta a Mariana.
- **Pago aprobado y recibido en Shopify** (mismas tres condiciones de 2.A) si
  es pedido web. Si no, no se envía.
- Cliente con documento válido (tabla de 2.A). Si no, **no se envía**: la DIAN
  la rechazaría y una rechazada contabilizada es más trabajo que una no
  enviada. Se reporta.
- `l10n_co_edi_type = "01"` (factura de venta) y `l10n_co_edi_operation_type =
  "10"` (estándar) en facturas; en notas, el tipo y concepto que les
  corresponde. Si viene vacío o raro, no se envía; se reporta a Mariana.
- `invoice_date` no vacío. **No cambies la fecha de una factura contabilizada**:
  si la DIAN la rechaza por fecha, lo decide Mariana.
- `journal_id` 25 (facturas), 28 (notas débito) o 33 (notas crédito). Nada de otro diario.
- **Mismo día (regla DIAN FAD09e, verificada el 2026-11-30):** la fecha de
  generación de la factura (`l10n_co_edi_post_time`, fecha en que se
  contabilizó) debe ser **igual al día del envío**. Si se contabilizó un día
  anterior y nunca fue aceptada, la DIAN la rechaza. Solución probada: pasarla a
  borrador y volver a contabilizarla hoy, en lote
  (`execute_method account.move button_draft args=[[ids]]` →
  `action_post args=[[ids]]`). Conserva el número FACV, la `invoice_date` (fecha
  de la venta) y el pago. Hazlo **justo antes** de enviar, el mismo día.
  Aplica también a facturas ya rechazadas por FAD09e.
- **Líneas en $0** (obsequios, p. ej. "AGUARDIENTE Y COSMETIQUERA OBSEQUIO"): la
  DIAN las rechaza (**FAW01**: falta `PricingReference`, el valor de referencia
  del regalo). No envíes esa factura; repórtala. El valor comercial de
  referencia lo define Mauricio.

---

## Paso 3 — Resumen y "sí"

Muestra, antes de escribir nada:

```
Facturar (N órdenes):  S0…, total $…
   · por canal: web N · showroom N · mayoristas N
No se facturan (N): orden · motivo · quién resuelve
Enviar a la DIAN (N facturas): FACV… a FACV…, total $…
   · con correo al cliente: N · solo DIAN (sin email): N
No se envían (N): factura · motivo · quién resuelve
```

Cifras en COP con separador de miles (`519.600`). Espera un **"sí"**
explícito. Si la persona quiere solo una parte ("solo envía las de hoy",
"solo FACV4 a FACV10"), haz solo eso.

---

## Paso 4 — Facturar desde la orden

La factura **siempre nace de la orden de venta** (así queda el vínculo
`sale.order.line ↔ account.move.line` y la orden pasa a `facturado`). Nunca
`create_record account.move` para una venta con orden.

1. Si la orden no tiene `journal_id = 25`, fíjalo antes de facturar:
   `update_record sale.order ids=[so_id] values={"journal_id":25}`.
2. Asistente de facturación (`_create_invoices` es privado y Odoo lo bloquea por API):
   ```
   execute_method sale.advance.payment.inv create
     args   = [{"advance_payment_method":"delivered","sale_order_ids":[[6,0,[so_id]]]}]
     kwargs = {"context":{"active_model":"sale.order","active_ids":[so_id],"active_id":so_id}}
   execute_method sale.advance.payment.inv create_invoices args=[[wizard_id]]
   ```
   Devuelve *"cannot marshal None"* pero **sí crea la factura**. Léela con
   `search_read account.move domain=[["invoice_origin","=","S0…"],["state","=","draft"]]`.
   Si no aparece, reintenta esa orden **una** vez; si sigue sin factura, repórtala.
3. Revisa el borrador: `journal_id == 25` (si salió en otro, cámbialo a 25
   **mientras siga en borrador**), cliente igual al de la orden,
   `amount_total` igual al de la orden, ninguna línea de producto sin
   `sale_line_ids`.
4. Fecha: `invoice_date` = **fecha de hoy en Bogotá** (`YYYY-MM-DD`). La factura
   electrónica se expide el día que se emite.
   *(Los pedidos web los factura `sincroniza-shopify-odoo` con la fecha del
   pedido; esta skill solo factura lo que quedó pendiente.)*
5. Contabiliza: `execute_method account.move action_post args=[[inv_id]]`, y
   comprueba `state == "posted"` y que `name` empiece por `FACV`.
6. La orden debe quedar con `invoice_status == "invoiced"`.

La factura recién contabilizada pasa a la cola del paso 5.

---

## Paso 5 — Enviar a la DIAN (y al cliente)

**Siempre en lote** (decisión del 30-nov-2026). La organización exige
aprobar cada llamada a Floox, así que enviar de a una factura cuesta dos
aprobaciones por factura. En lote son **2 llamadas para toda la corrida**,
igual que *Acción → Enviar* con varias facturas seleccionadas en Odoo.

1. Crea **un** asistente con todas las facturas aprobadas en el paso 3:
   ```
   create_record account.move.send.batch.wizard
     values={"move_ids": [[6, 0, [<id1>, <id2>, ...]]]}
   ```
2. Léelo y revisa el resumen:
   ```
   search_read account.move.send.batch.wizard domain=[["id","=",<wiz_id>]]
     fields=["summary_data","alerts"]
   ```
   - `summary_data.co_dian.count` tiene que ser igual al número de facturas.
     Si es menor, alguna no está habilitada para la DIAN. **No envíes**,
     sácala del lote y repórtala a Mariana.
   - `summary_data.email.count` es cuántas llevan correo. Odoo omite solo
     a los clientes sin email (CUANTIAS MENORES, etc.), que van solo a la DIAN.
     El aviso `account_missing_email` es normal y no bloquea.
3. Envía:
   ```
   execute_method account.move.send.batch.wizard action_send_and_print args=[[<wiz_id>]]
   ```
   Devuelve *"Se están enviando facturas en segundo plano"*. Odoo las procesa
   por su cuenta (tarea interna) en unos minutos. Así fueron FACV227–276 el
   30-nov-2026.
4. Espera unos minutos y verifica todo el lote con **un solo** `search_read`
   (paso 6). Las que sigan sin estado DIAN aún están en cola; vuelve a
   consultar más tarde. No reenvíes porque una tarde.

**Envío individual** (`account.move.send.wizard` con `move_id`,
`extra_edis = ["co_dian"]`, `sending_methods` `["email"]` o `[]` y
`action_send_and_print`): úsalo solo para **reintentar una o dos facturas**
puntuales, por ejemplo una rechazada que ya se corrigió.

**Mismo día (FAD09e):** el lote se envía el mismo día en que se contabilizaron
las facturas. Si no, primero se recontabilizan (paso 2.C).

---

## Paso 6 — Verificar el resultado

```
read_records account.move ids=[<inv_id>]
  fields=["name","l10n_co_edi_state","l10n_co_edi_cufe_cude_ref","l10n_co_edi_document_ids","is_move_sent"]
search_read l10n_co_edi.document domain=[["move_id","=",<inv_id>]]
  fields=state,message,datetime,identifier  (el más reciente)
```

| Resultado | Qué hacer |
|---|---|
| `invoice_accepted` y CUFE no vacío | ✓ Lista. Anota CUFE y avisos (FAJ43b, etc.) |
| `invoice_pending` | Espera un momento y vuelve a leer. Si en el documento `show_button_get_status = true`, se puede consultar el estado desde Odoo (botón *Consultar estado*); si sigue pendiente al final de la corrida, va al informe como *"pendiente de respuesta DIAN"* |
| Error *"Intente más tarde"* al enviar | La DIAN estaba saturada, pero a veces la factura **igual queda aceptada**. Lee el estado antes de reintentar |
| `invoice_rejected` con **FAD09e** | Se contabilizó otro día. Borrador → contabilizar hoy → reenviar (ver 2.C) |
| `invoice_rejected` con **FAW01** | Línea en $0 sin valor de referencia. No reenviar; reportar a Mauricio |
| `invoice_sending_failed` | Lee `message`. Reintenta **una** vez (pasos 5.1–5.4). Si vuelve a fallar, no insistas: repórtalo a Mariana con el mensaje |
| `invoice_rejected` | **No reenvíes.** Copia del `message` la regla y el motivo (p. ej. *"FAD06: …"*) y repórtalo a Mariana. Corregir una rechazada (volver a borrador, ajustar, reenviar, o nota crédito) lo decide ella |
| Error *"al momento de generar el adjunto UBL"* | Odoo frenó el envío: faltan datos del cliente o del diario (ver 2.A). No llegó a la DIAN. Sigue con las demás facturas y reporta qué campo falta |
| Sigue vacío (`false`) | El envío no se hizo. Revisa el chatter de la factura (`mail.message`), reintenta una vez y si sigue vacío, repórtalo |

Si **3 facturas seguidas** fallan o son rechazadas por el mismo motivo,
**detén la corrida**: es un problema de configuración o del servicio DIAN, no
de cada factura.

Correo: si el cliente tenía email, en el chatter debe aparecer el mensaje
*"A continuación encontrarás tu factura FACV…"* con el PDF adjunto. Si no
aparece, anótalo (la factura igual quedó válida ante la DIAN).

---

## Paso 6b — Nota crédito (solo si se pide expresamente)

La skill no anula nada por su cuenta. Cuando quien corre la skill pide una
nota crédito (p. ej. una factura duplicada o una devolución):

1. Asistente de reversión desde la factura, **en el diario NCFV (33)**:
   ```
   execute_method account.move.reversal create
     args   = [{"date":"<hoy>","reason":"<motivo>","journal_id":33,
                "l10n_co_edi_description_code_credit":"<código>"}]
     kwargs = {"context":{"active_model":"account.move","active_ids":[inv_id],"active_id":inv_id}}
   execute_method account.move.reversal refund_moves args=[[wizard_id]]
   ```
   Códigos: `2` Anulación (total), `1` Devolución parcial, `4` Ajuste de precio…
2. Revisa el borrador: `move_type = out_refund`, diario 33, `l10n_co_edi_type =
   "91"`, `l10n_co_edi_operation_type = "20"`, mismo cliente, líneas y total.
3. `action_post` → el nombre debe quedar `NCFV<n>`.
4. Envía con el asistente del paso 5 (plantilla *Credit Note (DIAN): Sending*,
   correo al cliente si tiene email) y verifica como en el paso 6.

Si una nota quedó en otro diario: `button_draft` → `name = "/"` →
`journal_id = 33` → `name = "NCFV<n>"` → `action_post` → reenviar (así se
corrigió NCFV1). Al contabilizarla, Odoo la cruza con el saldo de la factura
(la factura queda `reversed`) y la orden de venta vuelve a `por facturar`:
anótalo en el informe para que nadie la vuelva a facturar.

---

## Paso 7 — Informe

**Encabezado:** fecha y hora (Bogotá), cuenta Floox, quién aprobó, rango
enviado.

**Resumen:**
- Órdenes facturadas: N · total $…
- Facturas enviadas: N · aceptadas N · pendientes N · rechazadas N · fallidas N
- Correos enviados: N · solo DIAN (sin email): N

**Tabla por factura:** factura · orden · `#Shopify` (si es web) · cliente (nombre
y tipo de documento, **sin el número**) · total · estado DIAN · CUFE (primeros
12 caracteres) · correo (✓ / sin email) · observaciones.

**Aparte, con su dueño:**
- Rechazadas y fallidas, con el mensaje de la DIAN → Mariana.
- Órdenes no facturadas y por qué (cancelada en Shopify, cliente sin
  documento, total que no cuadra…) → Verónica / Camila / Mauricio según el caso.
- Facturas no enviadas por revisión previa (cliente sin documento, tipo de
  operación vacío, otro diario) → Mariana / Camila.
- Avisos de la DIAN en facturas aceptadas (FAJ43b, RUT01, FAK41), agrupados
  por regla con la cantidad.
- Borradores sin orden (`FACV1`) → Mariana.

Si alguien pide el informe por correo, muestra el borrador y espera un "sí".

---

## Reglas de oro

- **Nunca a Falabella.com.** Ni facturar ni enviar a la DIAN a FALABELLA.COM SAS (4390). Las ventas del marketplace se facturan a cada comprador (2026-12-04).
- **Ninguna línea en $0** llega a la DIAN: se revisa en lote antes de enviar.
- **Nada de antes del corte.** Pedidos web ≤ #35781 se facturaron en World
  Office: en Odoo no se facturan ni se envían a la DIAN.
- **Solo con pago aprobado y recibido en Shopify** (`PAID`, saldo 0,
  transacción `SUCCESS`). Pendiente de pago no se factura.
- **Revisar antes de enviar.** Lo que acepta la DIAN no se edita; solo se
  corrige con nota crédito/débito.
- **La factura nace de la orden.** Nunca una factura a mano para una venta con orden.
- **Solo FACV, NDFV y NCFV van a la DIAN.** Notas crédito siempre en NCFV. Nunca INV, BONO ni los diarios de pruebas.
- **En lote, con pocas aprobaciones.** Un asistente de envío para toda la corrida. Si fallan 3 o más por el mismo motivo, se para y se revisa la configuración.
- **Rechazada no se reenvía.** Se reporta a Mariana con el motivo.
- **Pedido web cancelado en Shopify no se factura.** Se reporta; la skill no
  cancela órdenes.
- **No se editan clientes, productos, precios ni fechas** de facturas
  contabilizadas. Lo que falte se reporta a su dueño.
- **No se borran ni se cancelan** órdenes ni facturas.
- **El correo va solo al cliente de la factura**, con la plantilla de Odoo.
- **Ante duda, detente.** Mejor una factura sin enviar que una rechazada o mal emitida.

---

## Particularidades de Odoo 19 (SaaS) por API

- Los métodos que empiezan por `_` están bloqueados. Usa los asistentes.
- `action_post`, `create_invoices` y `action_send_and_print` pueden devolver
  *"cannot marshal None"*: la acción **sí** se ejecutó. Verifica leyendo.
- `read_records` del asistente de envío sin `fields` explícitos falla con
  *"cannot marshal None"* (campo `alerts`). Pide solo los campos de la ficha.
- `default_get` del asistente no trae `extra_edis` ni `sending_methods` (son
  calculados): hay que crear el asistente y leerlo.
- Los asistentes (`account.move.send.wizard`) son temporales; Odoo los borra
  solo. No hace falta limpiarlos.
- `account.move.send.batch.wizard` procesa en segundo plano: espera unos 4
  minutos y verifica el lote con un solo `search_read` (FACV353–FACV378 se
  aceptaron así el 2026-12-04).

---

## Anexo — Estado y pendientes

**Al 2026-11-27:**
- **Corte World Office = #35781** (informado por Operaciones el 2026-11-27).
  Desde #35782 se factura en Odoo. La primera factura de Odoo enviada a la DIAN
  después del corte fue **FACV92 (#35783)**.
- ⚠️ **FACV4 (#35692) quedó duplicada**: se envió a la DIAN el 2026-11-27
  (CUFE `be8978eab4e7…`) en la primera prueba de esta skill, antes de conocer
  el corte, y ese pedido ya estaba facturado en World Office. La clienta
  recibió el correo. **Anulada con NCFV1** (concepto 2, aceptada por la DIAN
  el 2026-11-27, correo a la clienta). FACV4 quedó `reversed` y la orden
  S00965 volvió a "por facturar": **no se factura** (≤ corte). El cobro de
  Mercado Pago PAY00941 ($105.929) quedó sin factura en Odoo → Mariana.
  *(Por esta falla existe la regla del corte.)*
- **Facturas aceptadas el 2026-11-27 después del corte:** FACV92–FACV106
  (FACV99–FACV106 = #35786, #35790, #35792–#35797, cargados ese día con
  `sincroniza-shopify-odoo`). Último pedido en Odoo: **#35797**. #35782 sigue
  `PENDING` en Shopify (no cargado).
- Desde el 2026-11-27 la DIAN devuelve también el aviso **FAK41** (nombre/código
  de municipio) en casi todas las facturas: es solo notificación.
  FACV96 y FACV97 (CUANTIAS MENORES) fallaron primero por datos faltantes del
  cliente; se completaron y se aceptaron.
- **FACV5–FACV91** (pedidos ≤ #35781, contabilizadas en Odoo, nunca enviadas a
  la DIAN): son duplicados contables de World Office. **No se envían.** Qué
  hacer con ellas en Odoo (pasarlas a borrador y cancelarlas) lo decide Mariana.
- **#35782** está `PENDING` en Shopify (Mercado Pago sin confirmar) y no está
  en Odoo. #35786 es del mismo valor y está pagado: probablemente fue el
  reintento de la misma clienta.
- Pedidos pagados que todavía no están en Odoo (#35786, #35790, #35792 en
  adelante) → los carga `sincroniza-shopify-odoo`.
- Una prueba del 25 y 27-nov mostró que la DIAN acepta facturas con fecha de
  2 días antes (FACV4).
- 4 órdenes por facturar: S00177–S00180 (#35241–#35244), **canceladas en
  Shopify** → no se facturan; falta cancelarlas en Odoo (Verónica/Mariana).
- `FACV1` (borrador de prueba, 1.000) sin orden.

- **2026-11-30:** las tareas automáticas del 28 al 30-nov contabilizaron
  FACV107–FACV262 sin enviarlas; al enviarlas el 30-nov la DIAN rechazó por
  FAD09e. Se volvieron a contabilizar ese día y se enviaron. Por eso: **enviar
  a la DIAN el mismo día en que corre la sincronización**.

- **2026-12-04:** se cargaron #36060–#36077 y se facturaron a cada comprador
  los 10 pedidos de Falabella pendientes (#35863, #35901, #35940, #35959,
  #35971, #35972, #36005, #36035, #36048, #36075). Lote de 29 facturas:
  **26 aceptadas (FACV353–FACV378)**; **FACV301 (#36001), FACV332 (#36037) y
  FACV348 (#36054) rechazadas por FAW01** (línea en $0) → Mauricio/Mariana.
  FACV333 (#36038, total 0) no se envió por lo mismo. La factura de #36068
  quedó en borrador (cliente sin ciudad) → Camila.

**Pendientes por confirmar con Mariana:**
1. **Fecha de factura** para órdenes que se facturan días después de la venta:
   hoy la skill usa la fecha de emisión (hoy). Confirmar.
2. **Destino de FACV5–FACV91 en Odoo** y del pago PAY00941 (Mariana).
3. **Pedidos de otros canales** (showroom, mayoristas, eventos): confirmar con
   Mariana desde qué fecha o número dejaron de facturarse en World Office.
   Hasta tenerlo, una orden que no sea web **no se factura** sin confirmación
   expresa de quien corre la skill.
4. **Qué hacer con `FACV1`** (borrador de prueba).
5. **Tarea programada:** cuando la corrida manual esté probada, activar el modo
   desatendido (ver abajo).

**Modo programado (aún NO activo):** se activará cuando Operaciones lo
apruebe después de las corridas manuales. En ese modo: sin pregunta del paso 3,
la primera factura sola sigue siendo obligatoria, todo lo dudoso queda fuera, y
el informe se deja en el chat de la tarea.
