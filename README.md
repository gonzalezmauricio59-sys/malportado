# Mal Portado · Cócteles con identidad

Catálogo web con pedidos por WhatsApp.

**Link público:** https://gonzalezmauricio59-sys.github.io/malportado/

| Archivo | Qué es |
|---|---|
| `index.html` | El catálogo: tienda, eventos y cómo servir. Precios, productos y número de WhatsApp se editan en `CONFIG` y `PRODUCTOS` al inicio del `<script>`. |
| `propuesta-marca.html` | Propuesta de marca (logos, botella, flujo de pedido). |
| `hoja-pedidos.gs` | Script de Google Apps Script que anota cada pedido en la hoja "Pedidos Mal Portado" y avisa por correo. |

Cada pedido lleva un N° de orden (`MP-AAMMDD-XXX`, eventos `EV-AAMMDD-XXX`) que aparece en el mensaje de WhatsApp y en la hoja.
El número de versión (pie de página) sirve para saber si el navegador muestra la versión más nueva.
