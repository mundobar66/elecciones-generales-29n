# Resultados elecciones generales 29N · Yo amo Guadarrama

Página estática con accesos directos a los resultados oficiales del Ministerio del Interior para las elecciones generales del 29 de noviembre de 2026: Total España, Comunidad de Madrid y Guadarrama.

La página no carga ni muestra datos del Ministerio. Solo enlaza a su portal oficial.

## Publicación (GitHub Pages)

La página está en `index.html`. GitHub Pages la publica desde la rama **`gh-pages`**, carpeta raíz. Puedes verlo en **Settings → Pages**.

Dirección pública: https://mundobar66.github.io/elecciones-generales-29n/

**Importante:** lo que se publica es la rama `gh-pages`. Haz los cambios en `index.html` dentro de esa rama: en GitHub, elige `gh-pages` en el selector de ramas, abre `index.html` y pulsa el lápiz. Cada cambio se publica en uno o dos minutos. La rama `main` guarda una copia.

## Cambiar los enlaces de los tres botones

Edita `index.html` en **dos sitios** y usa la misma dirección en ambos.

**1. Configuración JavaScript**, al principio del bloque `<script>`, al final del archivo:

```js
const RESULTADOS_URLS = {
  espana: "https://resultados.29neleccionesgenerales.es/",
  madrid: "https://resultados.29neleccionesgenerales.es/",
  guadarrama: "https://resultados.29neleccionesgenerales.es/"
};
```

**2. Enlaces de respaldo HTML**, que se usan si JavaScript no se ejecuta. Son los tres `<a class="acceso" data-territorio="...">` dentro de `<nav class="accesos">`. Cambia su `href`:

- `data-territorio="espana"` → Total España
- `data-territorio="madrid"` → Comunidad de Madrid
- `data-territorio="guadarrama"` → Guadarrama

La aclaración «Por ahora, los tres botones abren el portal oficial…» desaparece sola en cuanto las tres direcciones de `RESULTADOS_URLS` sean distintas. Si se desactiva JavaScript, la aclaración sigue visible. En ese caso, puedes borrar el párrafo `<p class="aclaracion">` cuando cambies los enlaces de respaldo.

Usa solo direcciones copiadas del portal oficial. No inventes rutas ni parámetros.
