# Univerzoom 360° — Galería en GitHub Pages

Sitio público: https://blooderscrew1-alt.github.io/univerzoom-360-web/

Repositorio: https://github.com/blooderscrew1-alt/univerzoom-360-web

## Cómo administrar la página

1. Entrar a la URL pública y pulsar **Admin** (arriba a la derecha).
2. Usuario: `Univerzoom` · Contraseña: `estelita`.
3. Cambiar los parámetros deseados (título, mensaje, negocio, red social, proveedor de archivos, etc.).
4. Pulsar **🚀 Publicar a GitHub**.

En 1–2 minutos los cambios se ven para **todos los visitantes**, porque el botón
actualiza `config.json` en el repositorio y GitHub Pages vuelve a publicarlo.
Cada visitante carga `config.json` con cache-busting, así que no hace falta
que recarguen manualmente de forma indefinida.

### Token de GitHub (solo la primera vez)

El botón de publicación necesita un token con permiso de escritura:

- GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (fine-grained)** → **Generate new token**.
- Resource owner: `blooderscrew1-alt`. Repository access: **Only select repositories** → `univerzoom-360-web`.
- Permissions → **Contents: Read and write**.
- Copiar el token y pegarlo en el campo **Token de GitHub** del panel.

El token se guarda únicamente en el `localStorage` del navegador del administrador
(clave `uz360_github_v1`). **Nunca** se incluye en el código publicado. Si cambias
de navegador o dispositivo, vuelve a pegarlo.

### Alternativa manual

Si no quieres usar un token: en el panel pulsa **⬇ Descargar config.json** y
reemplaza el archivo `config.json` del repositorio (sin otro método, también
actualiza a todo el público).

## Estructura

- `index.html` — aplicación completa (galería + panel de ajustes).
- `config.json` — configuración pública que consume la página.
- Publicación: GitHub Pages, rama `main`, raíz `/`.
