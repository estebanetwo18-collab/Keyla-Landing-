# Landing Keyla · Costa Rica

Página puente one-page (mobile-first) para la campaña de Meta Ads con Keyla. Un solo `index.html` con CSS y JS embebidos, sin frameworks ni build.

## Archivos
- `index.html`: la landing completa.
- `assets/keyla.webp`, `assets/keyla-2.webp`: fotos de Keyla recortadas con fondo transparente.
- `assets/og.jpg`: imagen para compartir (provisoria, 1200×630).
- `assets/bg.webp` (opcional): si existe se usa como fondo; si no, queda el fondo hecho con CSS.

## Pendientes antes de publicar
- ~~`CTA_URL`~~ listo: los 3 botones llevan a `https://track.azarlatino.com/processing/click?btag=25833_35765` (si cambia, actualizar `CTA_URL` en el script **y** el `href` de los 3 botones).
- `PIXEL_ID` en el script (el Pixel solo se carga con un ID numérico real).
- Enlaces legales del footer (`#REEMPLAZAR-...`).
- `og:image` con la URL completa de la imagen.
- Quitar `<meta name="robots" content="noindex">` al pasar a producción.

## Vista previa local
```
npx serve . -l 4321
```
y abrí http://localhost:4321

## Vercel
Proyecto sin build: framework "Other", sin build command y con la raíz del repo como output.
