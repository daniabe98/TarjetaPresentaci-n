# Tarjeta de presentación

Tarjeta de perfil que reúne mi foto, mi presentación profesional y un acceso de contacto en una sola página.

La desarrollé en el módulo de Desarrollo de Interfaces de DAM para practicar la organización del contenido y los estados de interacción con HTML y CSS.

[**Ver la tarjeta publicada**](https://daniabe98.github.io/proyectos/tarjeta/)

## Decisiones de diseño

- **Jerarquía visual.** CSS Grid alinea el retrato y el nombre en la cabecera. Flexbox ordena los bloques de la tarjeta y separa los datos del perfil.
- **Retrato.** El recorte circular con `border-radius` y `object-fit: cover` conserva la proporción de la foto.
- **Estilo e interacción.** Las variables CSS reúnen la paleta. El enlace «Contactar» usa una transición con `::before` para mostrar el fondo azul al pasar el puntero.

## Abrir en local

Abre [`index.html`](index.html) en el navegador. Mantén en la misma carpeta [`styles.css`](styles.css) y [`Foto_CV_II.png`](Foto_CV_II.png) para que carguen los estilos y el retrato. La tarjeta funciona directamente desde el archivo.

