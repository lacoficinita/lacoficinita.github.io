# La Coficinita

Recetario personal hecho con Jekyll y la plantilla **Phantom** de [HTML5 UP](https://html5up.net/phantom)
(licencia Creative Commons Attribution 3.0, ver `LICENSE-plantilla.txt`). La atribución
«Design: HTML5 UP» del pie de página debe quedarse.

## Añadir una receta (formulario)
El formulario es [Pages CMS](https://pagescms.org), gratuito. Su configuración está en `.pages.yml`.
1. Entra en https://app.pagescms.org con tu cuenta de GitHub y dale acceso a este repositorio.
2. Abre «Recetas» y pulsa «Añadir». Rellena: nombre, foto, categorías, origen, raciones, tiempo,
   dificultad, ingredientes, pasos, vídeo, más fotos, notas y referencias.
3. Guarda. La receta aparece en la web en uno o dos minutos, siempre con el mismo formato.
Solo puede entrar quien tenga permiso de escritura en el repositorio, es decir, tú.

Si prefieres hacerlo a mano, copia `PLANTILLA-receta.md` en `_recetas/`.

## Publicar
En GitHub Pages basta con subir esta carpeta a un repositorio y activar Pages: GitHub construye la web solo.
Para verla en tu ordenador: `bundle install` y `bundle exec jekyll serve`.

## Fondo y categorías
- El fondo de ingredientes está hecho con iconos de [Lucide](https://lucide.dev) (licencia ISC, ver `LICENSE-iconos-lucide.txt`).
- Las categorías del filtro están en `_config.yml` (`categorias:`). Cada receta puede tener varias: `categorias: [Principales, Saludable]`.
- Las fotos de los platos se ven mejor cuadradas; si no lo son, se recortan al centro.
