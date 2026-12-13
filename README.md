# ☁️ Aprende qué es Google Cloud: storybook interactivo

**Versión:** v0.7.0 · **Idioma:** español · **Demo:** https://lankamar.github.io/aprende-que-es-google-cloud/

Una página única, en HTML, CSS y JavaScript sin frameworks, que explica los fundamentos de Google Cloud a quien empieza de cero: una portada, **10 capítulos** y un cierre, con diagramas en SVG, narración y navegación con teclado o con el dedo.

El contenido parte de la [documentación oficial de Google Cloud](https://cloud.google.com/docs/overview?hl=es). Los datos que cambian con el tiempo se verificaron el 13/12/2026: 43 regiones y 130 zonas, crédito de prueba de 300 USD por 90 días, y una VM `e2-micro` por mes en la capa gratuita.

## Por qué existe

La documentación oficial está pensada para quien ya sabe qué es una región o un proyecto. Este recorrido ordena los conceptos de entrada (nube, regiones y zonas, proyectos, formas de uso, cuenta gratuita, presupuesto, facturación y Cloud Shell) y pone el foco en lo que más asusta al principio: **cómo no recibir una factura inesperada**.

## Capítulos

| # | Capítulo |
|---|---|
| 00 | Portada |
| 01 | El mundo cloud |
| 02 | Recursos físicos y virtuales (regiones y zonas) |
| 03 | Global, regional y zonal |
| 04 | Proyectos |
| 05 | Tres formas de interactuar |
| 06 | Cuenta gratuita de 300 USD |
| 07 | Cómo registrarse |
| 08 | Alertas de presupuesto |
| 09 | Desactivar la facturación |
| 10 | Cloud Shell |
| 11 | Cierre |

## Cómo se usa

Abrí la demo, o descargá el repositorio y abrí `index.html`. Para la narración grabada hace falta también la carpeta `audios/`.

| Control | Acción |
|---|---|
| `←` `→`, puntos o swipe | Cambiar de capítulo |
| `Espacio` | Reproducir la narración del capítulo |
| `F` | Pantalla completa |
| `Home` / `End` | Primer / último capítulo |
| Botones **Voz** y **Efectos** | Pausar la narración y activar o desactivar los sonidos |

## Narración

Cada capítulo tiene un MP3 grabado con Gemini TTS en Google AI Studio (`gemini-3.1-flash-tts-preview`); los guiones están en `audios/guias-de-voz.md`. Si falta un MP3, la página lee el título y el comienzo del texto con la voz del navegador (Web Speech API). Muchos navegadores bloquean el audio automático al abrir la página: la narración empieza al tocar `Espacio` o al cambiar de capítulo.

## Estado y límites

- **Audios por regrabar:** los MP3 de los capítulos 02 y 06 se grabaron con datos viejos: dicen «40 regiones» y «f1-micro». La página y los guiones ya están corregidos.
- Sin conexión, la página funciona pero pierde la tipografía Inter, que se carga desde Google Fonts.
- Las imágenes de `assets/` son de referencia: la página no las usa, porque todos los gráficos son SVG en línea.
- Es material introductorio. Los precios y las condiciones de la capa gratuita cambian: conviene confirmarlos en la [página oficial](https://cloud.google.com/free) antes de crear recursos.

## Historial

- **0.7.0:** datos actualizados (regiones, zonas, `e2-micro`, facturación por segundo con mínimo de un minuto); arreglos:
  - la animación de salida ya no queda pegada al slide;
  - el audio se reproduce sin cargarse dos veces y sin caer a la voz del navegador cuando solo se bloqueó el autoplay;
  - apagar la voz también corta la voz del navegador;
  - se quitaron un botón «?» sin función y una errata («recurto»).
  
  También se agregaron una licencia MIT y una verificación automática.
- **0.6.x:** README y publicación en GitHub Pages.
- **0.5.0:** primera versión del storybook.

## Licencia

MIT. Ver `LICENSE`.

---

*Investigación de Marcelo, basada en evidencia y a la espera de la revisión de sus pares.*
