# Conciliación con el extracto (paso 8.2 en detalle)

Se lee solo cuando el extracto de la pasarela cubre la fecha del cobro.


La factura solo pasa a **`paid`** cuando su cobro se casa con una línea de
extracto (`account.bank.statement.line`) del diario de la pasarela.

**Mercado Pago (diario 17, MPAG)** — el extracto ya se importa desde los reportes
de liquidación de MP (líneas `MP SETTLEMENT <medio>`), con estas reglas
verificadas el 2026-11-25:
- `account.bank.statement.line.ref` **==** `paymentId` de la transacción de
  Shopify. Ese es el único criterio de cruce; **no** emparejes por monto o fecha.
  ```
  search_read account.bank.statement.line
    domain=[["journal_id","=",17],["ref","=","<paymentId>"]]
    fields=id,date,amount,payment_ref,ref,is_reconciled
  ```
- El `amount` del extracto es el **neto** (ya sin comisión de MP). Ej.: #35191
  cobró 154.899 y el extracto trae 148.990,23 → comisión 5.908,77.
- Casos:
  1. **No hay línea con ese `ref`** (MP aún no liquidó o el extracto no se ha
     importado; a hoy el extracto llega hasta 2026-10-31) → la factura queda
     `in_payment`. Reportar como *"pendiente de extracto MP"*.
  2. **La línea ya está `is_reconciled = true`** → no tocarla; reportar si no es
     con esta factura.
  3. **Neto == monto del pago** (sin comisión) → conciliar:
     ```
     # línea por cobrar de la factura
     search_read account.move.line
       domain=[["move_id","=",inv_id],["account_id.account_type","=","asset_receivable"],["reconciled","=",false]]
     execute_method account.bank.statement.line set_line_bank_statement_line
       args=[[<st_line_id>], [<receivable_line_id>]]
     ```
  4. **Neto < monto del pago** (comisión): conciliar la línea por cobrar como en
     el caso 3 y llevar el residuo a la cuenta de comisión de pasarelas con
     `execute_method account.bank.statement.line set_account_bank_statement_line
     args=[[<st_line_id>], [<id de la línea residual del extracto>], <cuenta comisión>]`.
     ⚠️ **Mientras la cuenta de comisión siga PENDIENTE (Mariana), no hagas este
     caso:** deja la factura `in_payment` y reporta *"conciliable, falta cuenta de
     comisión"* con bruto, neto y comisión calculada.
  5. **Neto > monto del pago**, o una línea que cubre varias transacciones → no
     concilies; reportar a Mariana.
- Después de conciliar, **leer de nuevo** y verificar: la línea de extracto
  `is_reconciled = true`, la factura `payment_state = "paid"` y
  `amount_residual = 0`, y el `account.payment` del paso 7 sin duplicar el cobro
  (`is_matched = true` o la factura sin residuo negativo). Si la factura queda con
  saldo a favor del cliente o pagada dos veces, **detente**: deshaz con
  `action_undo_reconciliation` sobre la línea de extracto y reporta.
- La **primera** conciliación de cada corrida se hace sobre **un solo pedido** y
  se verifica completa antes de seguir con el resto.

**Addi (23), Shopify manual (30), Shopify sin pasarela (31), Falabella (32)** — a
2026-11-25 estos diarios **no tienen extracto cargado**. Para ellos:
- Se hace la comprobación 8.1 completa.
- Se busca igual la línea de extracto (por `ref`/`payment_ref` con el
  `paymentId`, el n.º de pedido `#NNNNN` o el n.º de orden Falabella). Si existe
  y el monto coincide exacto, se concilia como en el caso 3; si no, la factura
  queda `in_payment` como *"pendiente de extracto <diario>"*.
- **Nunca** crees líneas de extracto a mano para forzar la conciliación: el
  extracto es lo que la pasarela o el banco dicen que entró. Cargarlo le toca a
  Mariana.
- *Shopify manual* (transferencias, efectivo, datáfono): la plata real entra a
  un banco o a caja. La conciliación de esos cobros la define Mariana; mientras
  tanto, solo comprobación 8.1.

