# Miniteca pad

Botonera de sonidos para fiestas, pensada para iPhone.

## Publicar en GitLab Pages

1. Crea un proyecto nuevo en GitLab (puede ser privado o público).
2. Sube esta carpeta tal cual: `public/`, `.gitlab-ci.yml` y este README.
3. GitLab ejecuta el pipeline solo. Cuando termine (1-2 min), la dirección aparece en
   **Deploy → Pages** del proyecto, algo como `https://TU-USUARIO.gitlab.io/miniteca-pad/`.

## Instalar en el iPhone

1. Abre esa dirección en Safari.
2. Compartir → "Añadir a pantalla de inicio".
3. Abre la app desde el icono y carga tus sonidos ahí.

## Actualizar

Sube los cambios y, en `public/sw.js`, cambia `VERSION` (por ejemplo a `miniteca-v2`).
Abre la app con internet dos veces para que tome la versión nueva.
