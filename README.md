# Sofás y sillones a medida · Dilan Home

Cotizador online para clientes finales: eligen el modelo, la medida (o los módulos) y la tela, y ven al instante el precio estimado en efectivo y de lista (cuotas con tarjeta). El pedido llega por WhatsApp.

- Sitio estático (HTML + CSS + JS), sin servidor. Misma estética que el cotizador de cortinas.
- En la web **no se nombra al proveedor ni su marca**.

## Precios

- `data/catalogo.js` tiene los **precios en efectivo al público**, ya calculados y redondeados. No tiene costos ni la fórmula: esos datos se guardan aparte, fuera de este repo, y el archivo se genera con un script.
- Precio de lista (cuotas) = efectivo × `recargoLista` (en `config.js`), redondeado a $1.000.
- La **tela no cambia el precio**. Si un modelo tiene promo, se cotiza el precio más bajo.
- Los módulos (Suncity, Oslo, Estocolmo) suman módulo por módulo; si la combinación coincide con una combinación promo, se usa el precio promo.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html`, `style.css`, `app.js` | La web |
| `config.js` | Recargo de lista, redondeo, WhatsApp |
| `data/catalogo.js` | Modelos, medidas y precios en efectivo (archivo generado, no editar a mano) |
| `data/telas.js` | Telas disponibles (12 líneas, 148 colores) |
| `img/m/` | Fotos de los modelos |
| `img/t/` | Muestras de telas |

## Cuándo actualizar

Cuando llegue una lista nueva, se actualizan los datos privados y se vuelve a generar `data/catalogo.js`. Nunca subir costos a este repo: es público.

## Probar en la PC

```bash
python -m http.server 8000
```

y abrir http://localhost:8000
