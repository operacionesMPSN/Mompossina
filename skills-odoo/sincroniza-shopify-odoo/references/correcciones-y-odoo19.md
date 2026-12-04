# Correcciones y particularidades de Odoo 19

## Corregir una SO ya facturada

No agregues la línea faltante solo a la factura:
1. Agregar la línea a la **orden de venta**.
2. Volver a facturar esa SO con el asistente `sale.advance.payment.inv` (paso 7)
   o, si la factura sigue **en borrador**, rehacerla desde la SO y volver a
   validar el vínculo del paso 9.

Si la factura ya está publicada y enviada a la DIAN, no la toques: la diferencia
va en una nota crédito/débito nacida de la SO, y se avisa a Mariana.

## Particularidades de Odoo 19 (SaaS)

- `set_line_bank_statement_line` y `set_account_bank_statement_line` (módulo
  `account_accountant`) son públicos y funcionan por API sobre **una** línea de
  extracto a la vez (`ensure_one`).
- `action_confirm`, `action_post`, `_create_invoices` y `action_create_payments`
  pueden devolver `None` y el XML-RPC lanza `"cannot marshal None"`. **La acción
  sí se ejecutó.** No reintentes a ciegas: verifica con un `search_read`.
- `get_server_info` puede fallar porque la versión es `saas~19`. No bloquea.
- **Métodos privados bloqueados:** por XML-RPC no se puede llamar nada que
  empiece por `_` (p. ej. `_create_invoices`). Usa los asistentes públicos.
- **Clientes por nombre:** si el match por nombre exacto trae un cliente con
  email **y** teléfono distintos a los de Shopify, es otra persona: crea uno
  nuevo y anótalo en el informe. No reutilices por nombre en ese caso.
- **Transacciones fallidas:** solo cuentan las de `status = SUCCESS`; un pedido
  con dos pasarelas puede traer una fallida (p. ej. Addi) y una exitosa.
- **Si la sesión se reinicia a mitad de camino** (pasó el 2026-11-27 entre
  `action_confirm` y restaurar fechas), antes de seguir lee el estado real en
  Odoo (órdenes, facturas y pagos de esta corrida) y continúa desde ahí sin
  duplicar nada. `action_confirm` ya hecho deja `date_order` en la hora de la
  corrida: restáurala.
- `aggregate_records` puede fallar sobre `sale.order.line`; usa `search_read`
  con pocos campos y agrupa con `jq`.
- Escribir `sale_line_ids` en una línea de una factura **publicada** está
  permitido: no altera valores ni la firma electrónica.

