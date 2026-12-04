# Histórico y decisiones anteriores

Solo de consulta. Nada de esto se corrige en las corridas, salvo que alguien lo pida expresamente y por escrito.

**Decisiones tomadas (2026-11-27 y 2026-11-30, Operaciones) — mandan sobre las del 25-nov:**
- **Corte World Office = #35781.** Hasta ese pedido se facturó en World Office; en
  Odoo solo se carga desde #35782. Reemplaza el corte anterior de #35690.
- **Solo pedidos con pago aprobado y recibido** (`PAID`, saldo 0, transacción
  `SUCCESS`).
- **Falabella.com es proveedor:** órdenes sin factura ni pago hasta que Mariana /
  contador definan a quién se factura la venta del marketplace.
- **Clientes con datos DIAN completos** (ciudad, departamento, R-99-PN, régimen 49).
- **El envío a la DIAN** se hace con `factura-envia-dian`, no en esta skill.
- **Notas crédito** en el diario NCFV (id 33).

**Decisiones tomadas (2026-11-25, Operaciones)** — las tachadas por el 27/30-nov se marcan *(reemplazada)*:
- Las facturas de la web se emiten en el diario **FACV** (id 25), no en *Sales*,
  **desde el pedido #35690**. *(Reemplazada: el corte vigente es World Office
  #35781.)*
- El documento del cliente se toma de `billingAddress.company`. Sin documento
  válido, el pedido se factura a **CUANTIAS MENORES** (4252, NIT 222222222-7).
- La skill llega hasta la **comprobación y conciliación del pago** (paso 8).
- Se crean en Odoo las referencias nuevas que lleguen de Shopify (paso 5).
- El diario de pago se asigna según la pasarela (paso 1 y 7).
- ~~Los pedidos del marketplace Falabella se facturan a Falabella con diario
  Falabella propio.~~ *(Reemplazada el 30-nov: Falabella es proveedor; orden sin
  factura ni pago.)*
- Los clientes se crean con los datos tal como aparecen en Shopify.
- Cliente Falabella marketplace = 4390 FALABELLA.COM SAS. Diario `FALA`
  (id 32) creado el 2026-11-25.

**Histórico hasta #35781 (World Office) — se deja como está.** Por decisión de Operaciones
(2026-11-25) estas inconsistencias **no se corrigen** en las corridas; solo se
tocan si alguien lo pide expresamente y por escrito. Se dejan anotadas para que
nadie las confunda con errores nuevos:
- **Huecos:** #34851–#35200 (10–31 oct 2026) existen pagados en Shopify y no
  están en Odoo. #34826 está reembolsado en Shopify (no se carga).
- **Fechas:** 24 SO de la corrida del 2026-11-19 tienen
  `date_order = 2026-11-19 15:57:03` (deben llevar el `createdAt` de Shopify).
- **Diarios:** los 350 pagos de la corrida del 2026-11-24 quedaron todos en
  *Shopify manual* (30); la mayoría son Mercado Pago o Addi. En la corrida del
  2026-10-20, 6 pagos quedaron en Bancolombia.
- **Falabella:** los pedidos de Falabella ya cargados tienen como cliente al
  comprador final (email `@falabella-noreply.com`); deben pasar al partner Falabella.
- **Sin factura:** S00177–S00180 (#35241–#35244), pagados en Shopify.
- **Sin pago:** INV/2026/00230 (S00241, #35305) por 988.000.
- **Costo 0** en las ~58 referencias creadas el 2026-11-24.
- **Clientes sin documento:** los clientes creados por corridas anteriores
  (`create_uid = 2`) quedaron sin `vat`. Para pedidos nuevos de esos clientes se
  completa el documento en el paso 4.2; no se hace un barrido retroactivo.
