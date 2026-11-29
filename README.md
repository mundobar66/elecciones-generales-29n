# Resultados elecciones generales 29N · Yo amo Guadarrama

Página estática con accesos directos a los resultados oficiales del Ministerio del Interior para las elecciones generales del 29 de noviembre de 2026: Total España, Comunidad de Madrid y Guadarrama.

La página no carga ni muestra datos del Ministerio. Solo enlaza a su portal oficial.

## Publicación (GitHub Pages)

La página está en `index.html`. GitHub Pages la publica desde la rama **`gh-pages`**, carpeta raíz. Puedes verlo en **Settings → Pages**.

Dirección pública: https://mundobar66.github.io/elecciones-generales-29n/

**Importante:** lo que se publica es la rama `gh-pages`. Haz los cambios en `index.html` dentro de esa rama: en GitHub, elige `gh-pages` en el selector de ramas, abre `index.html` y pulsa el lápiz. Cada cambio se publica en uno o dos minutos. La rama `main` guarda una copia.

## Cambiar los enlaces de los botones

Hay dos bloques de botones: **Congreso** (verdes) y **Senado** (amarillos). Cada uno tiene Total España, Comunidad de Madrid y Guadarrama.

Para cambiar un enlace, edita `index.html` en la rama `gh-pages`, en **dos sitios**, y usa la misma dirección en ambos.

**1. Configuración JavaScript**, al principio del bloque `<script>`, al final del archivo:

```js
const RESULTADOS_URLS = {
  congreso: { espana: "…", madrid: "…", guadarrama: "…" },
  senado:   { espana: "…", madrid: "…", guadarrama: "…" }
};
```

Un botón con la dirección vacía (`""`) no se muestra.

**2. Enlaces de respaldo HTML**, que se usan si JavaScript no se ejecuta. Son los `<a class="acceso" data-camara="…" data-territorio="…">` dentro de la sección de resultados. Cambia su `href`. Si un botón tenía el atributo `hidden`, quítalo.

Usa solo direcciones copiadas del portal oficial y de la vista de resultados (`/escrutinio/…`), no de la de constitución de mesas (`/mesas/…`).
