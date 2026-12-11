# Clásicos en CD · Catálogo

Vitrina web del stock de CDs, vinilos, DVDs, Blu-rays, VHS y revistas de @clasicos_en_cd.
Son tres archivos (`index.html`, `catalogo.js` y la carpeta `fotos/`), sin dependencias ni paso de compilación.

## Probarlo en local

**VS Code**: abrí la carpeta, instalá la extensión *Live Server* y hacé clic en "Go Live".
O simplemente abrí `index.html` en el navegador.

## Publicarlo gratis con GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `clasicos-catalogo`) y subí estos archivos.
2. En el repo: **Settings → Pages**.
3. En *Source* elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guardá.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/clasicos-catalogo/`.

## Actualizar el catálogo desde el Excel

Si `catalogo-clasicos.xlsx` está junto a `index.html`, la web lo lee y lo usa en lugar de `catalogo.js` (que queda como respaldo). Hay que mantener la hoja **Catálogo** y el orden de columnas de la plantilla. Para actualizar: editá el Excel y reemplazá el archivo en GitHub (Add file → Upload files, con el mismo nombre). Funciona publicado en GitHub Pages o con Live Server, no abriendo el `index.html` con doble clic.

## Dónde editar

Los datos están en `catalogo.js`, generado desde la exportación de Discogs (más recientes primero). Para actualizar el catálogo basta con reemplazar ese archivo.
Cada ítem tiene: código, formato, artista, título, año, sello, país, versión, estado, precio, stock, color de tapa y género.

- El 14.º valor de cada ítem (opcional) es el número de release de Discogs; si está, la ficha muestra el botón "Ver en Discogs".
- Formatos válidos: `cd`, `vinilo`, `dvd`, `bluray`, `vhs`.
- Stock válido: `disponible`, `reservado`, `vendido`.
- El enlace de contacto está en la variable `IG`.

## Portadas

Cada ítem busca su imagen en este orden:

1. **Foto propia**: `fotos/CODIGO.jpg` (por ejemplo `fotos/CD-001.jpg`).
2. **Portada ilustrativa** del [Cover Art Archive](https://coverartarchive.org) (MusicBrainz), solo para CD y vinilo. Se muestra con la etiqueta "Imagen ilustrativa", porque puede corresponder a otra edición del mismo disco.
3. **Bloque de color**, si no hay nada de lo anterior.

Notas:
- La búsqueda en MusicBrainz se hace de a un pedido por segundo y el resultado se guarda en el navegador (`localStorage`), así que no se repite en cada visita.
- Funciona al publicarlo (GitHub Pages) o con Live Server. Hay que probarlo con discos reales, porque la coincidencia por artista y título no es perfecta.
- Antes de publicar, revisá las reglas de uso del servicio de búsqueda de MusicBrainz.

## Pendiente

- Leer los datos desde la planilla de Google Sheets (publicada como CSV) en lugar del array fijo.
- Agregar el formato "Revista".
- Subir tus fotos reales a `fotos/`.
