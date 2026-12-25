# Revisión visual de FolioDesk 1.4

## Dirección

- Producto: organización del escritorio mediante carpetas y widgets.
- Carácter: tranquilo, preciso y familiar.
- Entorno: una mesa de trabajo neutra que deja destacar el contenido.
- Momentos: las vistas reales de materiales y widgets, sin decoración detrás de los controles.
- Firma: el búho original de FolioDesk y un pequeño indicador de selección con el énfasis elegido.

## Alcance

Se mantiene la distribución y el funcionamiento de la versión 1.4. Se eliminan las manchas radiales de color del fondo y los degradados decorativos de las tarjetas. Los temas claro y oscuro comparten roles para fondo, panel, control, selección, texto y separador. Cambiar el énfasis afecta los estados y controles, sin teñir toda la superficie.

Consumidores revisados: editor de carpetas, editor de widgets, preferencias, menús de selección, selectores de color, buscador, confirmaciones, guía y tarjeta de arrastre. El buscador conserva su superficie translúcida; los controles conservan su legibilidad. Las sombras de menús y guías son neutras.

Las muestras de materiales conservan sus efectos y colores porque representan contenido del producto. También se conservan el espectro del selector de color, el progreso de sliders y los indicadores de interruptores. No se cambian materiales de escritorio ni configuraciones existentes.

Las pasadas de espaciado, iconos, textos, tipografía, distribución y movimiento conservan los contratos ya probados de 1.4: controles de anchura limitada, editor sin scroll general, iconos existentes, acciones sin rebote y animaciones de entrada breves. La intervención principal es color, jerarquía de superficies y eliminación de decoración. No se añaden funciones ni dependencias.

## Procedencia

Revisión guiada por **Unslop**, de **Damir Sokolovsky (@heydamir)**: <https://github.com/heydamir/unslop>, revisión `620163eedb3529d9cd23a3994ed8d287d06f760d`, publicada bajo **CC BY 4.0** (<https://creativecommons.org/licenses/by/4.0/>). Se aplicaron sus criterios al software Electron existente; no se incorporan páginas de demostración ni recursos de marketing. La licencia Apache 2.0 de FolioDesk permanece intacta.

## Verificación

- `npm test`: 46 pruebas correctas.
- `node test/editor-fit-1.4.cjs`: siete editores de widgets y carpetas en cuatro tamaños, sin scroll general ni controles ocultos.
- `node test/ui-1.1.cjs`: materiales, selector de color, énfasis y editor adaptativo correctos.
- `node test/ui-neutral-1.4.cjs`: superficies neutras e independientes del énfasis, contraste del texto, translucidez del buscador y confirmaciones en ambos temas.
- Capturas en `test-output/1.4-unslop`; revisión visual de carpetas, tema claro y buscador oscuro.

Las pruebas visuales usan Edge/Playwright ya disponibles en el equipo y datos ficticios. La aplicación real se abre después con un perfil temporal independiente. No se instala, desinstala ni sustituye la entrega aprobada del escritorio. La revisión manual del usuario precede al nuevo instalador.
