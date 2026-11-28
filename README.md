# Mates Pepe – página web

## Subirla a GitHub Pages (paso a paso)
1. Entrá a https://github.com e iniciá sesión (o creá una cuenta gratis).
2. Tocá **New repository**. Nombre: `matespepe` (o el que quieras). Dejalo en **Public** y creá el repositorio.
3. Tocá **uploading an existing file** y arrastrá **todo el contenido de esta carpeta** (no la carpeta en sí):
   `index.html`, `datos.js`, `.nojekyll` y la carpeta `img`. Después **Commit changes**.
   - Si el archivo `.nojekyll` no se ve en tu computadora, no pasa nada: el sitio funciona igual.
4. Andá a **Settings → Pages**. En *Build and deployment* elegí **Deploy from a branch**, rama **main**, carpeta **/ (root)** y **Save**.
5. Esperá 1 o 2 minutos. Tu página queda en `https://TU-USUARIO.github.io/matespepe/`.

## Cómo actualizar stock, precios y fotos
Esta versión es estática: no tiene el botón "Editar". Los cambios se hacen en GitHub:
- **Stock, precio, nombre u ocultar un producto:** abrí `datos.js` en GitHub, tocá el lápiz (editar), cambiá los valores y **Commit changes**. Ejemplo: `"p22":{"stock":2}`.
- **Foto nueva:** subí la imagen a la carpeta `img` (de preferencia .jpg, hasta unos 1000 px de ancho) y en `datos.js` poné su nombre sin `.jpg` en el campo `photo`.
- **Producto nuevo:** agregá una línea con un código que empiece con "c", por ejemplo
  `"c1":{"cat":"Mates","name":"Mate nuevo","price":30000,"stock":1,"custom":true}`.
- Los códigos p0, p1, p2… son los productos de la lista original, en orden (mirá la lista `B` dentro de `index.html`).
Los cambios se ven online uno o dos minutos después.
