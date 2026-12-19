# ROSSIUM Optimizer

**Optimiza y diagnostica tu PC con Windows** para jugar y trabajar. Revisa tu hardware, entiende qué ajustes convienen y compara mediciones reales antes y después.

[Descargar ROSSIUM Optimizer 24.0.0](https://github.com/KendoXternal/rossium-optimizer/releases/download/v24.0.0/rossium-optimizer.exe) · [Ver todas las versiones](https://github.com/KendoXternal/rossium-optimizer/releases) · [Web oficial](https://rossium.xyz/key-gratis)

## Qué incluye

- **Guía ROSSIUM:** recomendaciones según tu PC y el uso que le das.
- **Ficha de tu PC:** procesador, memoria, gráficas, discos y otra información útil para revisar o compartir con soporte.
- **Diagnóstico y mediciones:** FPS, tiempos de fotograma, uso de recursos, ping y más datos observados en tu propio equipo.
- **Ajustes de Windows:** rendimiento, energía, latencia, red, privacidad y personalización, con explicación y nivel de riesgo.
- **Perfiles de juego e historial:** revisa los cambios aplicados y revierte los que admiten restauración.
- **Herramientas de mantenimiento:** ayuda a revisar inicio, procesos, cachés y archivos grandes antes de decidir qué limpiar.

Las funciones concretas pueden cambiar entre versiones. Algunos ajustes requieren permisos de administrador o reiniciar Windows. Revisa la explicación y el riesgo de cada opción antes de aplicarla.

## Gratis y Premium

### Gratis

La licencia gratis de 24 horas permite probar las funciones base disponibles en la aplicación. Puedes solicitarla desde ROSSIUM; se requiere una cuenta con correo verificado y Discord vinculado. La key gratis se reclama mediante el bot oficial.

### Premium

Una licencia Premium activa habilita funciones adicionales, como la Puntuación ROSSIUM, recomendaciones avanzadas y opciones de personalización: temas, colores, fuentes, fondo propio, mira personalizada y favoritos.

Hay licencias de 7 días, 30 días, 1 año y de por vida. La compra y la gestión de licencias se hacen en [rossium.xyz](https://rossium.xyz/key-gratis); GitHub se usa para descargar el programa y consultar sus versiones.

## Descargar y verificar

1. Descarga rossium-optimizer.exe desde la sección [Releases](https://github.com/KendoXternal/rossium-optimizer/releases/latest).
2. Comprueba el SHA-256 publicado en la misma release. Para la versión **24.0.0**, el valor es:

   ~~~text
   FA1FCF8C57DD732CFF8CA4E6BC0DE73954C37D16BF7F896FF4C8F0D05BF11F2B
   ~~~

3. En PowerShell, comprueba el archivo con:

   ~~~powershell
   Get-FileHash .\rossium-optimizer.exe -Algorithm SHA256
   ~~~

El actualizador de ROSSIUM verifica el manifiesto firmado y el hash del ejecutable. El archivo no tiene firma de editor Authenticode, así que Windows SmartScreen puede mostrar una advertencia; verifica que lo descargaste desde esta release oficial y compara el hash antes de abrirlo.

## Rendimiento y seguridad

Las mediciones y resultados dependen del PC, el juego, la escena, la resolución, los controladores y la conexión. **No se garantiza un aumento fijo de FPS.** Algunos cambios pueden afectar funciones de Windows; la aplicación muestra su explicación y riesgo y permite restaurar los que sean reversibles.

## Sobre este repositorio

Este repositorio publica la descripción del producto y sus versiones descargables. **El código fuente de la aplicación no está incluido.** Las nuevas versiones aparecen en [Releases](https://github.com/KendoXternal/rossium-optimizer/releases).

Para información, licencias y soporte, visita [rossium.xyz](https://rossium.xyz) o el [Discord oficial](https://discord.gg/uREQ5PmgBr).
