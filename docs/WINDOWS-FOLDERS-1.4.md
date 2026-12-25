# Carpetas Windows 11

El material/tipo `win11` utiliza el icono de carpeta que devuelve Windows al cerrarse y un panel de contenido propio de FolioDesk, inspirado en las pestañas del Explorador, al abrirse. No incrusta Explorer.exe ni altera ventanas del sistema. Su almacenamiento, restauración de archivos, alineación y controles de tamaño siguen siendo los de FolioDesk.

Solo admite forma cuadrada cerrada y tamaño ajustable. El tamaño expandido se configura por ancho/alto o con el ajuste directo existente. Los encabezados conservan nombres sin iconos ni controles de ventana. Pestañas y stack se limitan a la misma familia.

Por defecto se leen las preferencias de aplicaciones claras/oscuras y transparencia de Windows, sin modificarlas. El énfasis procede de `systemPreferences.getAccentColor`; no del énfasis de FolioDesk. Las notificaciones de tema y énfasis actualizan el aspecto. Alto contraste o transparencia reducida desactivan el fondo difuminado. Dos colores independientes permiten personalizar el icono cerrado y el panel expandido al desactivar Seguir apariencia de Windows. El contorno expandido usa el énfasis del sistema por defecto. Cerrada no lleva contorno por defecto: se activa con Contorno al cerrar. Todas las carpetas permiten un color de contorno propio o volver al automático, respetando Mostrar contorno.

En Windows se consulta de solo lectura la clave Personalize para evitar confundir el tema del sistema con un tema elegido para FolioDesk. Si no está disponible, se usa la información de Electron. El icono nativo se obtiene mediante SHGetStockIconInfo (SIID_FOLDER) y el extractor de alta resolución existente, en ejecución, sin redistribuir recursos gráficos de Windows. La muestra del editor tiene una representación vectorial propia como alternativa.

Las familias son Windows (`win11`), Cyberpunk (`cyber*`) y estándar (glass, gradientes y los anteriores Acrílico/Mica Windows). La misma regla se aplica a carpetas y widgets. Cambiar a una familia incompatible separa el miembro antes de modificarlo. Los stacks antiguos mixtos de widgets conservan los miembros compatibles y liberan los demás como widgets individuales, sin eliminar su contenido.

## Referencias y comprobaciones

- Windows Shell: <https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shgetstockiconinfo>
- Electron NativeTheme: <https://www.electronjs.org/docs/latest/api/native-theme>
- Electron SystemPreferences: <https://www.electronjs.org/docs/latest/api/system-preferences>
- `npm test`: familias y limpieza de grupos antiguos, además de las comprobaciones existentes.
- `BIBLO_TEST_WINDOWS=1` con Electron `test/grouping-1.3.cjs`: icono nativo, colores, forma obligatoria, controles en dos tamaños, bloqueo de mezcla, pestañas, stack, separación y cierre.
- Electron `test/widget-families-1.4.cjs`: menús, grupos compatibles y separación al cambiar material.
- Prueba empaquetada ampliada: archivos nuevos, carpeta Windows y apertura/cierre en perfil temporal.

Se preservan versión visible 1.4, identidad del instalador y perfiles existentes. No se prueba instalación/desinstalación sobre los datos personales del equipo ni se dispone de una sesión de Windows 10 para verificarla aquí.
