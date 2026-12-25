# Liquid Glass — revisión de 1.4

Las carpetas, los widgets y sus capas traseras comparten `glass-lens.js` y `glass-gpu.js`. La imagen de fondo se lee del archivo configurado por Windows o de su copia TranscodedWallpaper si el original falta o está dañado; no se capturan otras aplicaciones. Ante reemplazos temporales del archivo se conserva la última textura válida durante un máximo de 10 segundos, con reintento y recuperación automática. No se mantiene indefinidamente un fondo antiguo si desaparecen todas las fuentes.

- Los mapas de los estados cerrado y expandido se preparan antes de la animación y se reutilizan al abrir, cerrar o invertir el movimiento.
- Un contexto WebGL2 por ventana compone las superficies visibles. Las capas traseras filtran una franja suficiente para la refracción, sin procesar toda su zona oculta.
- La curva y el suavizado aumentan cerca del borde. La separación RGB es pequeña, depende de la refracción y del contraste del fondo, y deja el centro neutro. No es un borde pintado de colores.
- Un margen bajo el borde frontal une las superficies sin huecos de antialiasing. El centro de una superficie transparente sigue sin mostrar la placa trasera.
- La caché GPU admite hasta 12 mapas por ventana. No se copian resultados GPU a un canvas 2D durante la animación. La ruta SVG continúa disponible cuando no hay WebGL o se pierde su contexto; el corazón cerrado conserva esa ruta.
- Las muestras del editor utilizan un fondo neutro propio.

La construcción de la lente toma como referencia conceptual la explicación de [AmirHossein Aghajari](https://medium.com/@aghajari/liquid-glass-ios-effect-explanation-dabadd6414ae). Esta implementación pertenece a FolioDesk y no utiliza APIs privadas de Apple ni promete identidad con su compositor.

## Comprobación

`test/glass-stack-performance-1.4.cjs` compara cuatro aperturas/cierres con tres superficies Liquid Glass. En el equipo de desarrollo, los mapas generados durante el movimiento pasaron de 52 a 0 y el percentil 95 de duración de cuadro pasó de 216,8 ms a unos 17 ms. Son medidas locales con Edge headless; dependen de la GPU, los controladores y la carga del sistema.

`glass-gpu-1.4.cjs` verifica esquinas, dispersión localizada, centro neutro, fondo al mover, recorte trasero y pérdida del contexto. `glass-stack-seam-1.4.cjs` comprueba la unión de widgets y carpetas abiertas/cerradas al 100 %, 125 % y 200 % de escalado. `glass-electron-1.4.cjs` prueba las superficies reales de Electron.

## Editor y búsqueda

El mínimo del editor es 1000 × 780 píxeles lógicos, limitado por el área del monitor. Se conserva la adaptación por zoom para pantallas menores. El editor restaura sus estilos nativos de marco redimensionable, menú de sistema y maximización; las ventanas de carpetas y widgets no reciben estos estilos. Los tamaños de Snap que no alcancen el mínimo no son adecuados para este editor. Se han comprobado los estilos, los controles al tamaño mínimo y maximizar/restaurar; no se ha automatizado el gesto de arrastre hasta el borde de la pantalla.

`search-editor-1.4.cjs` bloquea deliberadamente la extracción de iconos y comprueba que aparecen los nombres, que los iconos llegan después sin mover los elementos y que una consulta obsoleta no conserva resultados. La instalación/actualización sobre un perfil personal y Windows 10 no se han probado en esta sesión.
