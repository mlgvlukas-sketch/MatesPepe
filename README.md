# Mates Pepe — GitHub Pages

Esta carpeta contiene la versión estática del catálogo de Mates Pepe, preparada para publicarse gratis con GitHub Pages.

## Publicar la página

1. Entrá a https://github.com/ e iniciá sesión.
2. Creá un repositorio nuevo con el nombre `mates-pepe` (puede ser público).
3. Subí estos archivos directamente a la raíz del repositorio:
   - `index.html`
   - `.nojekyll`
4. En el repositorio, entrá a **Settings → Pages**.
5. En **Build and deployment**, elegí **Deploy from a branch**.
6. En **Branch**, seleccioná `main` y la carpeta `/ (root)`. Guardá.
7. Esperá unos minutos. GitHub te va a mostrar la dirección de tu web, normalmente:
   `https://TU-USUARIO.github.io/mates-pepe/`

Si el repositorio se llama `TU-USUARIO.github.io`, la dirección será:
`https://TU-USUARIO.github.io/`

## Actualizar productos y precios

En esta versión, los productos y precios iniciales están escritos dentro de `index.html`.
Para modificarlos:

1. Abrí `index.html` en GitHub.
2. Tocá el lápiz (**Edit this file**).
3. Buscá la constante `B` dentro del `<script>`.
4. Editá los datos respetando el formato:

```js
["Mates", "Nombre del producto", 2, 25000]
```

El orden es: categoría, nombre, stock y precio. Las categorías válidas son:
`Mates`, `Termos`, `Bombillas`, `Yerberas y canastas`, `Combos`.

5. Guardá con **Commit changes**. GitHub Pages actualizará la web automáticamente.

## Importante: edición desde la propia página

El HTML original usaba servicios propios de Claude para:
- iniciar sesión y habilitar el botón **Editar**;
- guardar cambios de productos en una base de datos compartida;
- subir fotos y servirlas mediante una ruta privada.

Esos servicios no forman parte de GitHub Pages. Por eso esta versión mantiene el catálogo público y sus productos iniciales, pero no ofrece edición compartida ni subida de fotos desde la web. Para recuperar esas funciones hace falta conectar un backend (por ejemplo, Firebase o Supabase) y configurar permisos de administrador.

## Redes sociales

Los enlaces actuales de Instagram y Facebook se conservaron dentro del HTML.
