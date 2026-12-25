# Instalador FolioDesk 1.5

La entrega usa Inno Setup 7.1.1. `npm run dist` ejecuta `build/release.ps1`: pruebas, directorio Electron, compilador Inno, ZIP de fuentes y copia al escritorio. `build/inno.ps1` obtiene el compilador oficial mediante extracción en Temp; verifica firma del archivo original, versión y hash. No instala herramientas globales.

## Compatibilidad de actualización

- Alcance por usuario, x64, sin pedir permisos de administrador.
- Identidad heredada `local.carpetamica.widget`; perfil `Biblo Folder` conservado; ejecutable nuevo `FolioDesk.exe`.
- NSIS registra la ubicación en `HKCU\Software\fa15d167-5fb3-5e05-93e2-60d3b9384c20`. Se reutiliza únicamente si contiene `Biblo Folder.exe` o `FolioDesk.exe`. Se actualizan accesos/asociaciones e inicio con Windows, se comprueba el uso del ejecutable antiguo y se retira tras copiar el nuevo.
- Inno conserva su registro propio con el mismo identificador y sufijo `_is1`. El registro NSIS se retira solo después de completar la copia de la actualización en la ruta original.
- Nunca se ejecuta el desinstalador NSIS durante una actualización: su restauración de contenido pertenece exclusivamente a la desinstalación.
- `StorageRoot`, configuración, widgets y archivos existentes se conservan al actualizar.

## Restauración al desinstalar

Después de confirmar y antes de eliminar archivos, el evento `usUninstall` ejecuta la aplicación con `--restore-before-uninstall`. Un código distinto de cero provoca una excepción fatal y detiene la desinstalación. Inno 7.1.1 propaga esa excepción antes de `PerformUninstall`; no se utiliza un evento posterior que pueda ignorarla. Los destinos ocupados no se sobrescriben. La limpieza del perfil se realiza únicamente tras una restauración correcta.

## Evidencia y límites

| Comprobación | Resultado |
| --- | --- |
| Compilación Inno / versión / recursos | Correcta |
| Asistente oscuro, logo, detección y ruta de actualización | Revisado visualmente sin instalar |
| 135 archivos de ejecución frente a ASAR | Coinciden byte por byte |
| Aplicación empaquetada y perfiles sintéticos | Correcta |
| Restauración de archivos y destinos ocupados | Pruebas unitarias correctas |
| Instalación, actualización y desinstalación reales en VM | Pendiente; no se ejecutan sobre el perfil personal |
| Windows 10 y escalado mixto real | Sin VM disponible |
| Maximizar/restaurar editor en esta sesión | No confirmado; se conserva implementación anterior |

El EXE de FolioDesk no tiene firma comercial. La firma verificada de Pyrsys corresponde a la herramienta de construcción, no al instalador generado.
