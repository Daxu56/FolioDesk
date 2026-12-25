# Widgets de referencia para FolioDesk

Encargo del 29 de noviembre de 2026. Referencia: video local de Flux Widgets, 56 segundos. El material disponible es una presentación 3D, no una demostración de interacción. Se recrean composiciones con HTML, CSS y SVG propios, sin extraer logos, código ni recursos gráficos del producto de referencia.

## Dirección

- Producto: información y controles del PC en paneles de escritorio de FolioDesk.
- Carácter: legible, luminoso, preciso.
- Mundo: vidrio oscuro/claro con iluminación del borde inferior, adaptado al color elegido.
- Momentos: cifra principal y gráficos funcionales (nivel, esfera, trayectoria solar).
- Firma: borde continuo fino y luz inferior contenida; editor y navegación conservan la interfaz neutral de FolioDesk.

El encargo explícito de reproducir el acabado del video prevalece sobre recomendaciones genéricas de eliminar brillos/degradados. La riqueza se limita a los materiales de contenido; no se aplican glows al editor.

## Alcance actual de 1.5

La revisión vigente ofrece 17 diseños: once relojes (sin Cápsula), tres calendarios (mes, semana circular y reloj con mes), Tiempo compacto/pronóstico y Música. Fecha protagonista, Semana horizontal, Viento, Recorrido solar, Batería, Brillo, Sonido, Fotos y Temporizador se retiraron del catálogo y de sus categorías. Los datos y renderizadores antiguos siguen compatibles.

## Referencia inicial (histórica)

Relojes analógicos clásico/minimalista, digitales centrado/cápsula/apilado/en palabras/escala/ciudad; calendarios día, semana, orbital, mes y reloj+mes; tiempo compacto/pronóstico, viento, trayectoria solar; batería barras/anillo, accesorios; pantalla/brillo; volumen; música compacta/amplia; temporizador ordinario. Compatibles con los materiales, color, opacidad, contorno, tamaño, alineación y stacks existentes.

Excluir pasos, contactos, búsqueda Google, accesos de IA y temporizador de siestas. Los widgets locales existentes con notas/tareas/datos no se eliminan: continúan editables, aunque no forman parte del nuevo catálogo de referencia. Versión 1.5 (canónica 1.5.0), por indicación posterior del usuario; se conserva la identidad de instalación. Las entregas se actualizan mediante build/release.ps1 cuando se solicita una nueva compilación.

## Contratos

- Los datos de medios, batería, accesorios, audio y pantalla provienen de Windows, solo en memoria. No se simulan porcentajes ni canciones en ejecución normal. El editor puede mostrar datos de demostración identificados como vista previa.
- Una única conexión nativa de trabajo, creada bajo demanda, procesa comandos tipados; los renderers no reciben acceso al shell. Lecturas coalescidas/caché y límites de tiempo. Cerrar/suspender detiene sondeos.
- Multimedia compatible con sesiones multimedia de Windows. Las aplicaciones que no publican una sesión tienen estado vacío; botones no soportados están deshabilitados. El espacio inferior muestra únicamente la frase actual cuando hay letra sincronizada disponible.
- Sonido y brillo muestran controles directos, sin métricas técnicas. Sonido controla la salida de Windows y permite silenciar; el brillo depende del soporte del monitor.
- Una batería ausente, accesorio sin dato, falta de conexión o permisos no se representan como 0 %. Los avisos del temporizador funcionan con FolioDesk abierto; no despiertan la PC. Ubicación solo bajo consentimiento, sin historial.
- Cambios de modelo conservan identificadores, contenido y agrupación. Respaldo local antes de migrar preferencias existentes. Las pruebas usan perfiles aislados; jamás importan accesos del usuario.

## Verificación prevista

Pruebas de validación/migración, geometría y estados con datos controlados; controles nativos con adaptador simulado; lecturas reales sin cambiar brillo/volumen/reproducción del usuario; editor en mínimo y maximizado; cada tipo en tamaños pequeños, anchos y altos; materiales existentes y los acabados y paletas de referencia; stacks y reposo. Capturas comparables en tres rondas visuales como máximo.

## Acabados incorporados

Los acabados distinguibles del video se representan mediante 15 opciones editables. No se afirma recuperar sus shaders originales ni materiales que no se distinguen en la presentación.

| Familia visual | Opciones del menú |
| --- | --- |
| Oscuro con luz de color | Luz violeta, azul, verde, roja y ámbar |
| Claro con luz de color | Claro violeta, azul y cálido |
| Vidrio coloreado | Azul, verde, coral, violeta y ámbar |
| Blanco suave | Blanco suave |
| Reflejo facetado | Cristal facetado |

Se comparten las recetas en carpetas, widgets, muestras y capas traseras. Las 15 opciones se suman a los 41 materiales anteriores (56 en total). Color, opacidad y contorno siguen editables; las familias Windows, Cyberpunk y estándar conservan su separación.

## Compatibilidad y privacidad

Se usan sesiones multimedia de Windows; una aplicación sin sesión compatible no ofrece controles. Las letras en línea son opcionales. Volumen controla la salida de Windows, con un único deslizador y silencio. Las lecturas de hardware permanecen en memoria; elegir un accesorio guarda solo su identificador local como preferencia, sin historial. La disponibilidad de brillo y batería de accesorios depende del controlador. No se captura audio para identificar canciones o mostrar letras.

Los nuevos diseños de reloj conservan fuentes configurables. Las preferencias y contenido previos no se borran. Antes de la primera migración se crea settings-before-reference-widgets.json una sola vez, sin reemplazar un respaldo anterior. El catálogo excluye los tipos solicitados por el usuario y deja editables los widgets antiguos con datos.


## Música: portada y frase actual

La portada se obtiene del reproductor mediante GSMTC. El flujo WinRT se convierte con CreateStreamOverRandomAccessStream y se reduce a 512 px antes de transferirlo; si llega tarde se reintenta sin conservar la portada de otra canción. Si Windows no aporta imagen, una opción de Música permite consultar Deezer y después MusicBrainz/Cover Art Archive con título y artista. Se comprueban identidad y duración antes de mostrar una imagen pequeña. Hay caché limitada en RAM, tiempos máximos y fallos cacheados; no se solicita audio ni se consulta la biblioteca de archivos del usuario.

Letras en línea está activado por defecto y puede desactivarse en el editor. Al estar activado se consulta LRCLIB con título, artista, álbum y duración publicados por Windows; no se transmite audio ni se crea un historial. Se verifica identidad y duración, se comparten solicitudes en memoria y se respetan los límites y Retry-After. Si faltan tiempos fiables se muestra un estado discreto, sin inventar sincronización. Se muestra la frase actual; no se simula precisión por palabra a partir de tiempos de frase. Pausa, saltos y cambio de canción siguen la posición del reproductor. Animación de entrada breve, sin rebote, desactivable y compatible con movimiento reducido.

Referencias: [LRCLIB API](https://lrclib.net/docs), [letras de Apple Music](https://support.apple.com/en-la/105076), [metadatos Windows](https://learn.microsoft.com/en-us/uwp/api/windows.media.control.globalsystemmediatransportcontrolssessionmediaproperties), [conversión del flujo de portada](https://learn.microsoft.com/en-us/windows/win32/api/shcore/nf-shcore-createstreamoverrandomaccessstream).
