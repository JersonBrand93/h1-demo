# H1 Gourmet - menú digital con NFC

Propuesta de menú digital para H1 Gourmet. Es una página estática: no necesita servidor ni instalación.

## Archivos
- `index.html`: la página completa (diseño, lista de productos y lógica del pedido).
- `logo.png`: logo del negocio.
- `img/`: 90 fotos de productos (`p001.jpg` a `p090.jpg`).

## Qué cambiar para un cliente nuevo
En `index.html`:
- `WA_NUMBER`: celular de WhatsApp del negocio, con 57 al inicio.
- `MENU`: lista de categorías y productos (nombre `n`, precio `p`, foto `img`, descripción `d`).
- Número de Nequi: busca `300 000 0000` y reemplázalo.
- Logo, nombre y colores: sección de estilos al inicio (`:root`).

## Publicar
Sube la carpeta completa a Cloudflare Pages o Netlify (arrastrar y soltar). El enlace resultante se graba en el chip NFC.

## Importante
Las fotos y el logo pertenecen al negocio. Usa un repositorio privado y pide autorización antes de publicarlas.
