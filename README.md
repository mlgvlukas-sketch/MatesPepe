# Mates Pepe — GitHub Pages

Esta carpeta contiene la versión estática del catálogo, preparada para publicarse con GitHub Pages.

## Publicar en GitHub Pages

1. Entrá a https://github.com y creá un repositorio llamado `mates-pepe`.
2. Subí `index.html` y `.nojekyll` (también podés subir este README).
3. En el repositorio, abrí **Settings → Pages**.
4. En **Build and deployment**, elegí **Deploy from a branch**.
5. Seleccioná la rama `main` y la carpeta `/ (root)`, y guardá.
6. Esperá a que GitHub termine la publicación. La dirección aparecerá en esa misma sección de Pages.

## Actualizar productos

Los productos iniciales están en la constante `B`, al comienzo del `<script>` dentro de `index.html`.
Cada producto tiene este formato:

```js
["Categoría", "Nombre del producto", stock, precio]
```

Ejemplo:

```js
["Mates", "Mate imperial", 2, 38000]
```

Después de modificar el archivo, guardá y subí el `index.html` actualizado al repositorio.

## Importante sobre Firebase y el panel de edición

Esta versión publica el catálogo de forma estática. El panel de edición, la sincronización de cambios y la subida de fotos necesitan conectar Firebase (Authentication, Firestore y Storage) y adaptar el código para usar esos servicios. No pegues credenciales privadas ni claves de cuenta de servicio en el HTML.
