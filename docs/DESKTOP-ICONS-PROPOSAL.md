# Iconos del escritorio: viabilidad y comportamiento propuesto

Estado al 1 de diciembre de 2026: implementado el desplazamiento de iconos mediante IFolderView. También está implementada la importación al mantener una carpeta arrastrada sobre un icono durante dos segundos.

La opción Apartar iconos del escritorio está en Generales y se activa por defecto en el perfil normal. Los perfiles aislados de prueba no reposicionan iconos personales. Un worker STA consulta coordenadas físicas y busca celdas libres en el mismo monitor, respetando paneles e iconos existentes. No modifica archivos ni cambia las opciones de Explorer. Las operaciones pendientes se descartan al arrastrar, desactivar la opción o cambiar las áreas reservadas. Se vuelven a comprobar identidad y posición justo antes de mover cada icono; no se guarda ni transmite un inventario del escritorio. Si hay autoorganización o falta espacio, los iconos no se ocultan ni eliminan. No se restauran posiciones al cerrar: los iconos permanecen accesibles en el lugar libre.

Verificación: consulta real del Shell (21 iconos), llamada de posicionamiento conservando la misma posición, planificación con monitores negativos/sin espacio/autoorganización, cancelación de lecturas obsoletas. Pendiente verificación en Windows 10 y DPI mixto real.

Windows ofrece `IFolderView::GetItemPosition` y `SelectAndPositionItems` para consultar y cambiar posiciones. Microsoft desaconseja enviar mensajes directamente al ListView: desde Windows 10 1809 los cambios pueden perderse. La integración debe usar el Shell nativo en un worker STA con cancelación, fuera del hilo de interfaz.

## Opciones

- Apartar iconos del escritorio: voluntario y desactivable. Reservar las áreas visibles de carpetas y widgets, y buscar celdas libres para los iconos que las ocupan. Vigilar cambios del Shell para apartar también los archivos recién descargados. Si no hay espacio, avisar sin esconder ni eliminar elementos.
- Importar al mantener dos segundos: opción independiente en Ajustes → Carpetas, activada por defecto en el perfil normal. Los perfiles aislados requieren activarla expresamente. Un indicador de progreso muestra el icono concreto sobre el que está el punto de arrastre. Moverse a otro icono o terminar el arrastre cancela la espera. Solo al completarla se ejecuta la importación existente, conservando la ruta para devolverlo desde el menú del elemento. Los widgets no importan archivos.

La reposición solo cambia coordenadas; no mueve archivos entre directorios. La importación sí traslada el archivo o acceso directo real al almacenamiento de la carpeta. Papelera, Este equipo y otros elementos virtuales no se importan. Tampoco se siguen los destinos de accesos directos.

## Comprobaciones necesarias antes de activarlo

Consultar la autoorganización con `GetAutoArrange`; nunca desactivarla silenciosamente. Resolver el escritorio real mediante Known Folders, incluido OneDrive y elementos públicos; excluir los que no permitan una operación segura. Traducir coordenadas de vista, monitor y DPI. Probar reinicio de Explorer, monitores negativos, cambio de escala, falta de espacio y cancelación durante la espera. Conservar solo las posiciones alteradas por FolioDesk, sin guardar inventarios ni enviar datos del escritorio a servidores.

Fuentes primarias:

- https://learn.microsoft.com/windows/win32/api/shobjidl_core/nf-shobjidl_core-ifolderview-selectandpositionitems
- https://learn.microsoft.com/windows/win32/api/shobjidl_core/nf-shobjidl_core-ifolderview-getitemposition
- https://learn.microsoft.com/windows/win32/api/shobjidl_core/nf-shobjidl_core-ifolderview-getautoarrange
- https://devblogs.microsoft.com/oldnewthing/20211122-00/?p=105948

Prueba de importación: test/desktop-hover-native.cjs crea únicamente su propio archivo temporal en el escritorio, lo identifica por PIDL, verifica que siga fuera de la carpeta antes de dos segundos, lo importa y lo devuelve intacto; limpia el archivo y el almacenamiento al terminar. No usa archivos personales. Se validan raíz de escritorio (incluido OneDrive/público), posición del icono, identidad del archivo y botón pulsado antes de moverlo.
