# Bola Negra Night

Aplicación web de una sola página para acompañar una noche de cena y cine en
torno a «La bola negra» y los Sonetos del amor oscuro de Federico García Lorca.

Está pensada para el móvil y funciona sin build, sin dependencias y sin backend:
todo (HTML, CSS y JavaScript) vive en `index.html`.

## Qué incluye

Tres pestañas en una barra inferior fija, con desplazamiento entre secciones:

1. **Trivia LorcaCheck** — seis preguntas sobre Lorca y su obra, con
   corrección inmediata, dato explicativo y tres perfiles según los aciertos.
   La mejor marca se guarda en el dispositivo.
2. **Timeline** — tres hitos (1932, 1937 y 2017) en acordeón; cada uno se puede
   marcar como «vista» y el contador recuerda cuántos hilos has recorrido.
3. **Reparto** — seis fichas de personajes con filtro por época y buscador por
   nombre o intérprete. Al tocar una ficha se abre una hoja inferior con el
   retrato completo.

## Detalles técnicos

- **Sin instalación**: abre `index.html` o sirve la carpeta con cualquier
  servidor estático.
- **Manifest en línea**: los datos de la app para «añadir a pantalla de inicio»
  se generan en JavaScript y se inyectan como `data:` URI en base64, para que
  un único archivo siga siendo autosuficiente.
- **Icono generado**: el `apple-touch-icon` se dibuja en un `<canvas>` al
  arrancar, así no hace falta ningún PNG.
- **Persistencia local**: dos claves de `localStorage`
  - `bnn_trivia_best` — mejor número de aciertos (0-6).
  - `bnn_conexiones` — años marcados como vistos en la línea temporal.
- **Accesibilidad**: pestañas con `role="tab"`, `aria-selected` y navegación por
  flechas/Inicio/Fin; hoja inferior como `role="dialog"` con trampa de foco y
  cierre con `Escape`; avisos con `aria-live`; foco visible dorado y respeto a
  `prefers-reduced-motion`.
- **Única petición externa**: las tipografías de Google Fonts (Playfair Display
  e Inter), cargadas con `display=swap`. Si no hay red, se usan las del sistema.

## Contenido y decisiones editoriales

Los nombres de los seis personajes (Aurelio, Soledad, Marcos, Clara, Mateo,
Amalia) son inventados para esta guía: no reproducen la trama de la película ni
atribuyen hechos a personas reales. Los intérpretes sí son los del reparto
publicado, repartidos de forma plausible entre las tres épocas. La trivia y la
línea temporal usan datos verificables y atmosféricos, no sinopsis.

## Publicación

El repositorio incluye `.github/workflows/deploy.yml`, que publica la raíz del
proyecto en GitHub Pages cada vez que se hace `push` a `main`. También se puede
arrastrar la carpeta a [Netlify Drop](https://app.netlify.com/drop) como
alternativa inmediata.
