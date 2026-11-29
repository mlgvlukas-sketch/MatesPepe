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

## Panel de administración (admin.html)
Subí también `admin.html` al repositorio. Se abre en `https://TU-USUARIO.github.io/matespepe/admin.html`.
Desde ahí cambiás precios, stock, fotos, combos, portada y links, y tocás **Publicar cambios**: el panel guarda los cambios en tu repositorio y la página se actualiza sola en 1 o 2 minutos.

**Primera vez:** necesitás un token de GitHub.
1. GitHub → tu foto → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
2. Repository access: *Only select repositories* y elegí el repo de la página.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Copiá el token (empieza con `github_pat_`) y pegalo en el panel junto con `usuario/repositorio`.
El token queda solo en tu navegador; no lo compartas. Cualquiera puede abrir `admin.html`, pero sin el token no puede cambiar nada.
