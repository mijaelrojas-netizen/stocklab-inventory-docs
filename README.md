# stocklab-inventory-docs

Documentación de API **ficticia** ("Stocklab Inventory API") creada para las pruebas de QA de IonMind Sentinel (IONF-1583).
No corresponde a ningún servicio real; los dominios `*.example` no existen.

Publicada con GitHub Pages (rama `main`, carpeta raíz): https://mijaelrojas-netizen.github.io/stocklab-inventory-docs/

## Qué es

Sitio HTML estático (sin frameworks, sin CDNs, sin JS que genere contenido) que el crawler de IonMind
analiza para descubrir endpoints, y cuyo changelog revisa Sentinel. 35 endpoints bajo `/api/v3`,
más `POST /oauth/token` (OAuth 2.0 client credentials).

## Estructura

```
index.html                     Inicio: intro, base URL, auth, paginación, errores, rate limits, versionado
docs/products/                 Products (incl. variants)
docs/categories/               Categories
docs/warehouses/               Warehouses, zones, bins, stock por warehouse
docs/stock-movements/          Stock movements y adjustments
docs/inventory-counts/         Inventory counts
docs/suppliers/                Suppliers (CRUD)
docs/purchase-orders/          Purchase orders (crear, recibir, cancelar)
docs/webhooks/                 Webhooks y tipos de evento
changelog/index.html           Changelog (lo modifica ../aplicar-cambio.sh)
changelog/feed.xml             RSS del changelog
assets/style.css               Estilos compartidos
assets/site.js                 Solo cosmético (botón "Copy" en bloques de código)
```

## Reglas del changelog

`changelog/index.html` debe conservar el literal `<h1>Changelog</h1>` y cada entrada como
`<article>...</article>` (sin atributos), con la versión en `<h2>`. Las entradas nuevas se insertan
justo después del `<h1>`.
