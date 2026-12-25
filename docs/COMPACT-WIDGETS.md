# Widgets compactos

La composición se adapta al ancho y al alto reales. El usuario puede elegir dimensiones intermedias; los modos no imponen tamaños predefinidos.

## Referencias consultadas

- [Apple: Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets): jerarquía de información, tamaños legibles y contenido esencial en superficies pequeñas.
- [Android: Sizing](https://developer.android.com/design/ui/mobile/guides/widgets/sizing): puntos de cambio de composición y formatos cuadrados, altos y horizontales.
- [Android: Flexible widget layouts](https://developer.android.com/develop/ui/views/appwidgets/layouts): distintas distribuciones según el espacio, en lugar de escalar una única captura.
- [Samsung: Weather widgets](https://www.samsung.com/us/support/answer/ANS10007276/): variantes de tamaño, distribución e ilustración del tiempo.

Se adaptan los principios a FolioDesk, sin copiar iconos, fuentes o recursos de terceros. La referencia del usuario para tiempo compacto tiene prioridad: temperatura e ilustración, sin los detalles adicionales.

## Comportamiento

| Widget | Espacio reducido | Al disponer de más espacio |
|---|---|---|
| Reloj | Hora legible y AM/PM; se omiten fecha o adornos si no caben | Recupera fecha, segundos y composición elegida; disposición vertical cuando corresponde |
| Tiempo | En paneles de hasta 150 px de alto, solo temperatura e ilustración | Ciudad, descripción, datos secundarios y proveedor; atribución también en el tooltip |
| Calendario | Día actual; franja semanal en formato ancho | Semana vertical en panel estrecho/alto o cuadrícula mensual |
| Notas | Una nota y herramientas con iconos, repartidas en filas | Más tarjetas y texto; borrador conservado durante redimensionado |
| Tareas | Filas legibles y paginación, con entrada de texto conservada | Más filas sin scroll interno |
| Temporizador | Cuenta atrás y controles de inicio/pausa/reinicio con iconos | Estado, anillo y botones completos cuando caben |
| Sistema | CPU/RAM o la métrica elegida | Gráficas y datos secundarios |

`widget-sizing.js` comparte límites entre editor, modelos, stack y arrastre: ancho 120–1200 px y alto 96–1000 px. Los tamaños anteriores y el material elegido se conservan. Las dimensiones nativas pueden variar unos píxeles por el redondeo de Windows con DPI fraccionario; el contenido responde al área efectiva. El mínimo de expansión de las carpetas permanece independiente.

Liquid Glass dispone de un borde interior con luz direccional y sombra, recortado por la curva del panel. Se conserva el interruptor de contorno y el color personalizado existente. La misma terminación se aplica a las placas traseras; la unión sin huecos permanece comprobada.

Todas las pestañas de un grupo distribuyen por igual el ancho disponible, incluidas Windows 11 y Cyberpunk. Los nombres largos tienen puntos suspensivos y conservan su nombre completo en el tooltip. No se alteran el nombre guardado, los archivos ni las familias de agrupación.

## Comprobación

- `widgets-responsive-1.4.cjs`: siete tipos × once tamaños/proporciones; contenido principal y controles dentro del panel, sin scroll.
- `widget-compact-1.4.cjs`: quince estilos de reloj y borradores de notas/tareas durante cambios de tamaño.
- `widget-compact-electron-1.4.cjs`: tamaños nativos, stack compacto, límites del editor, temporizador funcional, borrador de nota y tres pestañas iguales.
- `tabs-equal-1.4.cjs`: ocho materiales/familias × tres anchos, tres pestañas de nombres desiguales, selección y tooltips.
- `glass-gpu-1.4.cjs`, `glass-stack-seam-1.4.cjs` y `material-outlines-1.4.cjs`: borde visible, transparencias, unión de capas y contornos.
