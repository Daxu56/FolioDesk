# Liquid Glass: preparación y transición

El mapa de refracción dependía del tamaño visible y solo conservaba la última variante. Un temporizador de 65 ms se reiniciaba durante la animación: el mapa expandido se generaba al terminar el cambio de tamaño, provocando un salto tardío.

Ahora cada lente conserva hasta cuatro mapas por tamaño, radio y densidad. La carpeta prepara cerrada y expandida antes de mostrarse. La imagen del fondo y su posición no forman parte del mapa de normales: mover una carpeta o cambiar el wallpaper no repite el cálculo geométrico.

Durante apertura y cierre se interpolan los dos mapas preparados siguiendo el tamaño real de la superficie. También se acompaña la posición del fondo con la misma curva de movimiento. No se generan mapas intermedios ni se codifica un canvas por cuadro. Una inversión rápida usa el avance visible actual. Los cambios instantáneos y la preferencia de movimiento reducido conservan su comportamiento.

Si cambia el número de archivos mientras la carpeta está cerrada, main anuncia las dimensiones previstas mediante un evento de solo lectura. El renderer prepara ese tamaño sin mover ni abrir la ventana. No se añaden permisos ni datos persistidos.

## Medición local

`test/glass-transition-1.4.cjs` alterna 14 veces superficies de 96×96 y 400×280 en Edge sin interfaz. Se excluyen las primeras dos muestras para comparar reutilización. La versión anterior se obtuvo de Git y se cargó mediante `BIBLO_LENS_PATH` para usar el mismo banco de prueba.

- Anterior: percentil 95 de 25,3 ms al alternar tamaños.
- Con caché: percentil 95 entre 0,3 y 0,5 ms; dos mapas generados para las dos dimensiones.
- La generación inicial sigue teniendo coste (aproximadamente 28–120 ms en estas ejecuciones, incluyendo calentamiento), adelantado a la preparación de la ventana. No se presenta como tiempo de cuadro ni como garantía de 60 FPS. La composición GPU y la carga de otras aplicaciones pueden variar.

La prueba de integración comprueba dos mapas listos en estado cerrado, cero codificaciones durante cuatro aperturas/cierres, mezcla intermedia, inversión rápida, cambio de contenido y estado instantáneo. Las pruebas de esquinas mantienen saltos del campo de normales inferiores a 12 canales en siete tamaños/radios. Capturas en `test-output/1.4-glass-transition`.

El renderizado compartido de widgets y capas traseras conserva la llamada anterior de la lente. Su caché está igualmente limitada; no se guarda el fondo del usuario en archivos nuevos.
