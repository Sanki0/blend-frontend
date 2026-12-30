# Blend — presentación para GitHub Pages

Sitio estático basado en la landing de Blend, con páginas para creadores y empresas. No necesita compilación, dependencias, autenticación ni API.

- `index.html`: presentación principal.
- `para-creadores/` y `para-empresas/`: páginas por audiencia.
- `styles.css` y `site.js`: estilos, idioma español/inglés y tema claro/oscuro.
- `.github/workflows/pages.yml`: publicación de la raíz del repositorio en GitHub Pages.

La página es una **presentación**, no una aplicación funcional. No recoge registros. El botón «Agendar conversación» conserva el enlace de Google Calendar que ya estaba en la landing anterior: verifica que corresponda a tu agenda antes de compartir el sitio.

## Ver en la computadora

Desde esta carpeta:

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000/`. Las preferencias de idioma y tema se guardan en el navegador cuando está disponible el almacenamiento local.

## Publicar en GitHub Pages

Este directorio es un repositorio Git independiente. Revisa sus cambios, configura su repositorio remoto si hace falta y súbelos a la rama `main`. En GitHub, selecciona **Settings → Pages → Build and deployment → Source: GitHub Actions**. El workflow se ejecuta al subir cambios a `main` y también se puede iniciar manualmente desde la pestaña **Actions**.

Para un repositorio llamado `blend-landing`, la dirección habitual será `https://<usuario>.github.io/blend-landing/`. Comprueba en Actions que la publicación terminó correctamente antes de compartirla.
