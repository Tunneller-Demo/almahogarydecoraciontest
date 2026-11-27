# Alma Hogar y Decoración

Herramienta interna del personal de una tienda de muebles y decoración en Costa Rica para llevar el inventario y registrar las ventas. No hay catálogo para clientes.

## Personal

**Personal**:
Persona de la tienda con acceso a la herramienta. Solo el Personal la usa.
_Avoid_: Usuario, staff, empleado

**Admin**:
Rol del Personal que fija el Coste, el Descuento y el Descuento máximo de cada Producto.
_Avoid_: Administrador, dueño, superusuario

**Vendedor**:
Rol del Personal que da de alta Productos y registra Ventas; ve el Precio y los Descuentos, nunca el Coste.
_Avoid_: Cajero, dependiente

## Inventario

**Producto**:
Mueble o artículo de decoración del inventario, con fotos, nombre, Precio, Etiquetas y stock.
_Avoid_: Artículo, ítem, mueble (como término genérico)

**Precio**:
Lo que paga el cliente por un Producto antes de cualquier Descuento.
_Avoid_: Precio final, PVP

**Coste**:
Lo que le cuesta el Producto a la tienda. Solo lo ve y lo fija el Admin.
_Avoid_: Precio real, precio de compra

**Etiqueta**:
Palabra clave que agrupa Productos del mismo tipo (banco, cama, clóset…) para encontrarlos. Cada Producto lleva una o más; cualquiera del Personal puede crear una nueva y el Admin las renombra, fusiona o borra.
_Avoid_: Tag, categoría

**Producto borrado**:
Producto que el Admin retira del inventario; deja de aparecer en búsquedas y en Ventas nuevas, se conserva para las Ventas pasadas y el Admin puede restaurarlo.
_Avoid_: Producto eliminado, archivado, agotado

**Descuento**:
Rebaja sobre el Precio de un Producto que fija el Admin y que el Vendedor ve y aplica.
_Avoid_: Promoción, oferta

**Descuento máximo**:
Límite que fija el Admin hasta el cual el Vendedor puede negociar la rebaja de un Producto en una Venta; hay uno general de la tienda que cada Producto puede sobrescribir.
_Avoid_: Tope, margen de negociación

**Rebaja negociada**:
Rebaja extra que el Vendedor acuerda con el cliente en una Venta, por línea o sobre el total, sumada al Descuento y sin pasar el Descuento máximo de cada Producto.
_Avoid_: Descuento extra, regateo

## Ventas

**Venta**:
Operación en la que el Personal vende uno o más Productos a un cliente, con datos del cliente opcionales.
_Avoid_: Pedido, transacción, orden

**Comprobante**:
Documento digital interno y no fiscal de una Venta, con número correlativo propio; no sustituye al tiquete o la factura electrónica de Hacienda, que se sigue emitiendo aparte. Enviarlo al cliente por WhatsApp o correo es opcional y por defecto no se envía; el de una Venta anulada sale marcado como anulado y no se envía.
_Avoid_: Factura, ticket, recibo

**Datos de la tienda**:
Nombre, cédula, dirección, teléfono y correo de la tienda que encabezan cada Comprobante; los mantiene el Admin.
_Avoid_: Datos fiscales, perfil de la empresa

**Forma de pago**:
Cómo pagó el cliente una Venta: efectivo, tarjeta, SINPE Móvil o transferencia.
_Avoid_: Método de cobro

**Venta anulada**:
Venta que el Admin deja sin efecto; se conserva marcada y su stock vuelve al inventario.
_Avoid_: Venta borrada, devolución
