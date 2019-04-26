## Imputaciones de empleados y máquinas en pedidos de venta

1. Campos necesarios a nivel de producto:
Se necesita disponer de 8 campos para poder establecer un precio de venta en función del tipo de jornada y el tipo de cliente. Cuatro campos para clientes normales, y cuatro más para clientes "VIP".

**Cliente normales:**
* Precio de venta (utilizar el campo existente list_price)
* Precio de venta Nocturno (regular_nigth_price)
* Precio de venta Festivo (regular_holiday_price)
* Precio de venta Nocturno/Festivo (regular_night_holiday_price)

**Clientes VIP:**
* Precio de venta VIP (vip_price)
* Precio de venta Nocturno VIP (regular_nigth_price)
* Precio de venta Festivo VIP (regular_holiday_price)
* Precio de venta Nocturno/Festivo VIP (regular_night_holiday_price)
