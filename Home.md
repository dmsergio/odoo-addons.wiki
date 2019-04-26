## Imputaciones de empleados y máquinas en pedidos de venta

### Campos necesarios a nivel de **producto**:
1. Se necesita disponer de 8 campos para poder establecer un precio de venta en función del tipo de jornada y el tipo de cliente. Cuatro campos para clientes normales, y cuatro más para clientes "VIP".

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

2. Heredar la vista formulario para:
* Ocultar el campo **list_price** (para así poder posicionarlo junto a los otros siete campos).
* Crear una nueva pestaña llamada "**Precios de venta**", en donde se colocarán los ocho campos en total. Sería preferible crear dos grupos para visualizar por una parte los cuatro campos de clientes normales, y los otro campos de clientes VIP.
* Tanto el ocultar el campo **list_price**, como la visualización de la pestaña con los nuevos campos, debe de poder visualizar/ocultar de forma dinámica en función de:
    * fasdfasdf