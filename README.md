# FolioDesk para Windows

FolioDesk es gratuito y de código abierto bajo [Apache License 2.0](LICENSE).

**1.5** incorpora un catálogo renovado de widgets: 4 tipos con 17 diseños y 15 acabados nuevos, disponibles también para las carpetas. Se conservan los materiales, archivos y entregas anteriores. Las carpetas nuevas usan Cristal mate; el catálogo de widgets propone acabados propios para cada diseño. Liquid Glass sigue disponible sin tinte añadido.

Los widgets admiten tamaños desde **120 × 96**, ajustados a celdas completas de la cuadrícula, y reorganizan su contenido según el ancho y el alto. En el tiempo compacto se muestran temperatura e ilustración; otros widgets priorizan los datos esenciales y recuperan los detalles al ampliarlos. Las notas y tareas conservan los borradores al cambiar de tamaño. Las pestañas de todas las carpetas reparten el ancho por igual y recortan los nombres largos. Liquid Glass mantiene su borde luminoso, también en widgets y capas traseras.

En **Material → Windows 11** puedes elegir una carpeta con icono clásico de Windows y panel con pestañas inspirado en el Explorador. Sigue el tema, énfasis y transparencia del sistema o admite colores propios; el tamaño cerrado y expandido se ajusta por separado. Windows 11, Cyberpunk y materiales normales forman familias de agrupación independientes, también en widgets.

El apartado **Widgets** ofrece once diseños de reloj, tres calendarios, tiempo compacto o con pronóstico y un reproductor de música. Se retiraron del catálogo Fecha protagonista, Semana horizontal, Cápsula, Viento, Recorrido solar, Batería, Brillo, Sonido, Fotos y Temporizador; los widgets ya guardados siguen funcionando y conservan sus datos. Los controles de música usan las sesiones multimedia publicadas por Windows. Si falta la portada, una búsqueda opcional en segundo plano compara título, artista y duración en Deezer y, como alternativa, MusicBrainz/Cover Art Archive. No envía audio ni guarda un historial. Los paneles adaptan su contenido al tamaño y funcionan en stacks. Los widgets anteriores con notas, tareas o datos locales se conservan editables, aunque no figuran en el catálogo nuevo. Solo Notas puede superponerse sobre otras aplicaciones, activándolo explícitamente con clic derecho. El tiempo usa [Open-Meteo](https://open-meteo.com/) con ciudad manual o ubicación bajo permiso, sin historial de ubicación. Consulta [diseños, materiales y compatibilidad](docs/REFERENCE-WIDGETS.md).

El instalador `FolioDesk-Setup-V1.5.exe` instala FolioDesk en Windows de 64 bits. Puedes pulsar **Instalar** con la ubicación de contenido sugerida o elegir otra. El asistente crea la carpeta si aún no existe. Para actualizar la edición principal, cierra FolioDesk desde la bandeja y ejecuta el instalador nuevo sobre la instalación existente. Conserva la ubicación de archivos que propone el asistente. FolioDesk conserva el perfil, las carpetas y sus ubicaciones de almacenamiento.

Los widgets se alinean sin encimarse. Arrastra uno al centro de otro para formar un stack de widgets; usa la rueda para pasar de uno en uno y el menú de clic derecho para separarlos. Cada widget conserva su contenido, material y colores. El ancho, el alto y el redondeo del stack se ajustan sin separar los widgets; todos sus miembros se adaptan al tamaño común. La fecha y el AM/PM tienen sus propios controles de tamaño.

## Novedades en 1.2

- Ajusta la refracción de Liquid Glass y observa el fondo al mover una carpeta.
- Oculta la vista previa de una carpeta cerrada y elige su icono y color.
- La guía de primer uso aparece junto a las carpetas del escritorio. Puedes omitirla con × y volver a consultar la guía en Ajustes.
- El instalador detecta instalaciones registradas y conserva su ubicación al actualizar.

## Uso

- La biblioteca abre primero en Carpetas y aparece directamente en su tamaño final. Carpetas y widgets se alinean con la cuadrícula blanca al soltarlos; mantén **Alt** para colocarlos libremente.
- La interfaz usa superficies neutras claras u oscuras, con el énfasis de Windows como predeterminado y Personalizado como alternativa.

- **Ctrl + Alt + Espacio** abre la biblioteca; **Ctrl + Espacio** abre Búsqueda si no has cambiado ese atajo. Ambos accesos siguen disponibles en la bandeja si otra aplicación ocupa las teclas. **Más opciones** abre la interfaz completa; Listo, Escape o un clic fuera cierran la biblioteca.

- La biblioteca inferior reúne carpetas y widgets con búsqueda y categorías. Arrastra una muestra a la cuadrícula del escritorio; se cierra al pulsar fuera. El editor de widgets aplica los cambios directamente y permite deshacerlos.
- El widget Fotos usa una carpeta local elegida por ti, sin subir ni mover sus imágenes. Volumen y brillo admiten tamaños compactos y ajustes con la rueda; el reloj permite cambiar por separado el tamaño de la hora y del texto secundario.

- Haz clic en la carpeta para abrirla. Vuelve a cerrarla con Escape o un clic fuera. Si has activado **Mantener expandida**, usa **Cerrar** en el menú de clic derecho.
- Arrastra la carpeta para moverla por el escritorio. Cerca de un borde, el panel se abre hacia el espacio disponible del monitor. Usa **Bloquear posición** en Opciones o en el menú de clic derecho para fijarla.
- Suelta archivos, vídeos, carpetas o accesos directos sobre FolioDesk para moverlos a su almacenamiento. El botón «−» devuelve un elemento a su ruta original. Si hay más iconos de los que caben, usa la rueda o el gesto de desplazamiento. Los puntos a la derecha indican la posición.
- Abre **Opciones** desde el menú de clic derecho o la bandeja. El tema y el idioma se despliegan en **Ajustes**, abajo en la barra lateral. Puedes cambiar el nombre, la forma, el color, el tamaño, el material y la ubicación de cada carpeta. Usa **Mostrar nombre en el escritorio** para controlar la etiqueta de la carpeta cerrada.
- Los materiales incluyen Liquid Glass, cristal esmerilado, Mica, sólido, transparente, acrílico y mica estilo Windows, y tres variantes inspiradas en Cyberpunk 2077: Arasaka, Militech y Kiroshi Optics. Los acabados translúcidos se actualizan cuando cambia el fondo de pantalla.
- **Ajustes → Opciones translúcidas** deja ver el escritorio detrás de la ventana de edición. Desactiva el interruptor para recuperar la opacidad habitual.
- **Ajustes → Modo rendimiento** pone las carpetas del escritorio en reposo en pantalla completa o después de 45 segundos en una aplicación maximizada. Vuelven a mostrarse al regresar al escritorio. FolioDesk avisa al crear la carpeta 15 y admite hasta 25.

**Disolver carpeta** está en el menú de clic derecho y en Opciones. Restaura el contenido antes de quitar la carpeta. El desinstalador hace lo mismo para todas las carpetas. Si un destino ya existe, revisa la ruta que indica el aviso y vuelve a intentarlo. Los archivos que se pudieron devolver antes de otro fallo permanecen en su destino original. Las actualizaciones conservan los archivos en sus ubicaciones configuradas.

En las formas ancha y alta se muestran hasta seis iconos. FolioDesk pide a Windows los iconos y miniaturas de alta resolución disponibles en el equipo. Conserva una copia del icono de un acceso directo cuando lo importas para seguir mostrándolo tras moverlo.

Abre la búsqueda visual con **Ctrl+Espacio** o desde el menú de FolioDesk. Escribe parte del nombre de un archivo o una extensión, como `.pdf`. Los resultados aparecen en las carpetas expandidas sobre el escritorio. Abre un resultado con un clic. Pulsa **Esc** o haz clic fuera para cerrar la búsqueda.

## Materiales, contornos y calendario

Cada material conserva su propio color y opacidad al cambiar de acabado. En **Ajustar contorno…** puedes elegir el color y un grosor de 1 a 6 px; también funciona en la carpeta Windows 11 expandida y en los widgets. Los cambios de apariencia no separan los widgets de su stack ni recolocan el grupo. Para cambiar a una familia incompatible hay que separar primero el widget.

**Notas** permite crear, seleccionar, editar, copiar, pegar y eliminar desde el propio widget, sin bloques de resaltado sobre el texto. El pegado largo conserva el contenido entre páginas de edición, hasta 20.000 caracteres por nota.

En **Calendario**, las flechas recorren los meses y el título vuelve al mes actual. Pulsa un día para destacarlo, nombrarlo o añadir un recordatorio. Los avisos se muestran mientras FolioDesk esté abierto y dependen de que Windows permita sus notificaciones. Puedes vincular un archivo `.ics` exportado de Windows, Outlook u otra aplicación; FolioDesk vuelve a leer ese archivo cuando cambia, sin modificarlo ni conectar cuentas. Esto **no sincroniza directamente una cuenta de Outlook**. Las fechas propias se guardan localmente. Consulta [alcance del calendario](docs/CALENDAR-1.4.md) para las limitaciones de importación.

## Capturas de pantalla

### Carpetas de escritorio y expandidas

![Carpeta Liquid Glass cerrada y expandida](docs/screenshots/liquid-glass.png)

### Formas y materiales

![Acrílico circular con la carpeta abierta a su lado](docs/screenshots/acrilico.png)
![Material Arasaka cerrado y expandido](docs/screenshots/arasaka.png)

### Configuración de carpeta

![Opciones de FolioDesk en tema oscuro](docs/screenshots/opciones-oscuro.png)
![Opciones de FolioDesk en tema claro translúcido](docs/screenshots/opciones-claro.png)

### Gestión de archivos y búsqueda

![Botón para devolver un archivo](docs/screenshots/devolver-archivo.png)
![Reordenar iconos dentro de una carpeta](docs/screenshots/reordenar-iconos.png)
![Búsqueda visual con un resultado filtrado](docs/screenshots/buscador.png)

[Ver todas las capturas](docs/screenshots)

## Idiomas

FolioDesk incluye español, inglés, portugués, francés, alemán, japonés, chino simplificado y árabe. El modo automático sigue el idioma de Windows cuando está disponible. **Importar idioma…** admite un JSON pequeño para cualquier etiqueta de idioma válida, incluidas las que se escriben de derecha a izquierda. Las cadenas que falten usan el idioma base disponible o el inglés.

```json
{
  "locale": "it",
  "direction": "ltr",
  "strings": {
    "options": "Opzioni",
    "folders": "Le mie cartelle",
    "lock": "Blocca posizione"
  }
}
```

La lista de claves está en `locales.js`. El instalador y los diálogos del sistema usan sus propios recursos de Windows e Inno Setup.

## Desarrollo

Requiere Node.js LTS en Windows. Desde la carpeta del proyecto:

```powershell
npm ci
npm run dev
npm start
npm test
npm run dist
```

`npm run dev` ejecuta FolioDesk con un perfil y almacenamiento propios en `%APPDATA%\FolioDesk Development`. `npm start` usa el perfil normal de FolioDesk. La herramienta nativa de arrastre se compila localmente con el compilador de .NET Framework incluido en Windows.

El instalador se genera en `dist/FolioDesk-Setup-V1.5.exe` con npm run dist, o en `dist/entrega-1.5` con build/release.ps1. Para probar la aplicación empaquetada se puede usar `npm run pack`. El instalador generado se distribuye sin firma digital.

FolioDesk comprueba si hay versiones nuevas al iniciar y periódicamente. **Buscar actualizaciones** permite comprobarlo en el momento. El aviso abre [GitHub Releases](https://github.com/Daxu56/Biblo-Folder/releases). El instalador se publica como archivo adjunto de una versión etiquetada, por ejemplo `v1.5`.

La licencia cubre el código del proyecto. El instalador distribuido fuera de Microsoft Store puede mostrar un aviso de SmartScreen porque se genera sin firma digital.

## Instalador y letras en 1.5

El asistente usa Inno Setup 7 con identidad FolioDesk y apariencia clara u oscura de Windows. Reconoce la ubicación registrada por las versiones NSIS anteriores y conserva el almacenamiento al actualizar. El compilador se extrae temporalmente de una descarga oficial verificada; no se instala una herramienta global. `npm run dist` o `build/release.ps1` generan el EXE y la entrega para GitHub.

El reproductor muestra frases de hasta seis palabras mientras hay reproducción y letras disponibles. Se contrae cuando se pausa o faltan letras, sin cambiar el tamaño común de un stack. En LRC con tiempos por línea, el avance dentro de una línea es aproximado; los tiempos reales por palabra se usan cuando existen. No se envía audio.

La biblioteca prepara su ventana en segundo plano cuando no hay un editor activo y la reutiliza hasta diez minutos tras cerrarse, con actividad reducida mientras está oculta. La cuadrícula se prepara una vez visible el panel. Las ventanas principal, de edición y de añadir comparten esquinas redondeadas. El widget de accesorios Bluetooth se retira del catálogo por falta de datos fiables en el equipo de prueba; los widgets ya guardados se conservan por compatibilidad.

Las opciones de una carpeta o widget abren primero su editor rápido, con cambios directos y secciones continuas de tamaño, apariencia, contenido y comportamiento. **Más opciones** abre la interfaz completa desde el editor rápido; **Editor completo** lo hace desde Añadir. El cambio entre Carpetas y Widgets conserva la ventana de biblioteca visible. Los materiales se ordenan por Windows, Sólidos, Glass, Translúcidos, Gradientes y Cyberpunk. Militech usa su paleta amarilla y Arasaka su paleta roja al seleccionar sus valores predeterminados; se conservan los colores personalizados. La muestra Transparente usa únicamente un borde claro, sin cuadrícula.

El reloj de mapa centra la zona horaria seleccionada o la del sistema, sin mostrar un nombre arriba. Usa coordenadas locales representativas de las zonas IANA y no consulta GPS. Las etiquetas antiguas Venezuela/Caracas se normalizan a America/Caracas; después se puede elegir cualquier otra zona.
