# Calendario en FolioDesk 1.4

Las flechas cambian de mes; el título vuelve a hoy. Al pulsar un día puedes marcar una fecha especial, escribir su nombre y activar un aviso con hora local. También puedes eliminar esa fecha desde el mismo formulario. El contenido se adapta a paneles pequeños sin añadir scroll al widget.

Los recordatorios propios se guardan en la configuración local y se comprueban cada 15 segundos mientras FolioDesk esté abierto. Se registran como entregados para no repetirlos después de reiniciar. Se recuperan avisos vencidos hace menos de 24 horas; no encienden el equipo ni funcionan con FolioDesk cerrado. El modo No molestar o los permisos de notificación de Windows pueden ocultarlos. Cambiar la fecha, el nombre o la hora permite programar de nuevo el aviso.

## Vincular un calendario existente

En el editor del widget, **Vincular calendario .ics…** abre un selector de archivos. Elige una exportación iCalendar de tu aplicación. FolioDesk conserva la ruta local elegida y consulta su fecha de modificación; si el archivo cambia vuelve a leerlo. Puedes cambiarlo o desvincularlo. Desvincular no elimina el archivo ni tus fechas propias.

La vinculación es de solo lectura: no inicia sesión, no conecta cuentas, no consulta archivos de Outlook sin selección ni añade eventos al calendario original. Exportar de nuevo sobre el mismo archivo permite actualizar los eventos mostrados. No es sincronización automática con la cuenta de Microsoft.

Microsoft sustituyó la antigua aplicación Correo y Calendario por Outlook. Su documentación describe exportaciones `.ics`, pero no una agenda común accesible sin integración de cuenta para todas las aplicaciones de escritorio:

- [Cambio de Correo y Calendario a Outlook](https://support.microsoft.com/en-us/outlook/outlook-for-windows-the-future-of-mail-calendar-and-people-on-windows-11)
- [Exportar datos del antiguo Calendario](https://support.microsoft.com/en-us/outlook/export-emails-and-contacts-from-windows-mail-or-people-and-import-to-new-outlook)

## Límites explícitos

- Hasta 500 fechas propias y archivos `.ics` de 2 MB; el lector limita la expansión a 5.000 fechas importadas.
- Se muestran fechas iniciales y repeticiones anuales sencillas, hasta 100 años. Las recurrencias avanzadas muestran su fecha inicial con un aviso; las excepciones deben comprobarse en el calendario de origen.
- La importación sirve para destacar días. No convierte los avisos del archivo en notificaciones de FolioDesk; las horas con zona propia no se usan para programar avisos. Para un aviso local, pulsa el día y configura su hora en FolioDesk.
- Un origen inaccesible muestra un aviso, conserva la vinculación y permite elegir otra vez el archivo. Los nombres se insertan como texto, nunca como HTML.

Las pruebas usan calendarios sintéticos y notificaciones simuladas; no acceden a cuentas, ubicación, agenda ni datos personales.
