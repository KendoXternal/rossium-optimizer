# Historial de cambios

Todas las versiones de ROSSIUM Optimizer. Cada una se publica en [Releases](https://github.com/KendoXternal/rossium-optimizer/releases) con su ejecutable y su huella SHA-256.

## v25.0.0 · Gratis permanente, activación Premium y nuevo diagnóstico

- **Gratis permanente**: abre el programa sin cuenta, Discord ni key. Incluye análisis del equipo, ajustes reversibles y funciones básicas de medición.
- **Activa Premium con tu key**: las licencias vigentes guardadas se recuperan al abrir. Para pegar una existente, abre «Licencia y actualizaciones». Si vence, puedes seguir usando Gratis.
- **Protección**: el cliente de producción usa el servidor oficial para activar Premium y comprueba la licencia firmada y su equipo. Las descargas desde el programa exigen firma y SHA-256.

- **Microtirones medidos de verdad**: la prueba ahora usa el temporizador de alta resolución de Windows y un hilo de prioridad crítica, así que ya no depende del reloj de 15,6 ms ni de si la ventana de ROSSIUM está en segundo plano. Antes, en algunos PC salían retrasos de ~15 ms que se achacaban por error a los controladores.
- **ROSSIUM te dice la causa, no solo el síntoma**: distingue si los tirones vienen de los controladores (DPC e interrupciones) o de Windows repartiendo mal la CPU, te muestra los programas que más procesador usaron durante la prueba y, si ya rastreaste «DPC por controlador», cruza los dos resultados en una conclusión clara («no es un controlador» o «el sospechoso es…»).
- **DPC por controlador con criterio realista**: hasta 1 ms es normal, de 1 a 2 ms puede cortar el audio y desde 2 ms causa tirones (antes avisaba desde 0,5 ms). Nombres más claros, con descripción de más controladores (AMD Crash Defender, audio HDMI, red Intel/Killer, Wi-Fi, Defender, criptografía de Windows…) y la columna de nombres más ancha.
- **Nuevo aviso: monitor conectado a la placa base**: si tienes tarjeta gráfica pero el cable del monitor va a la placa, ROSSIUM te lo dice (es la mejora de FPS más grande posible y es gratis). También avisa si la gráfica no tiene driver instalado. Ambos aparecen en «Tu PC» y en «¿Listo para jugar?».
- **«Tu PC» reconoce mejor tu equipo**: portátiles Intel de 10.ª a 13.ª gen con 4 cifras (i5-1135G7, i7-1260P…), Ryzen G de sobremesa (5600G, 8700G) ya no se tratan como portátil, arquitectura correcta de los Ryzen de portátil 5000 y 7000, Ryzen AI, Core Ultra de portátil, Radeon Vega 56/64 y gráficos integrados de AMD. El texto de la RAM y la pieza que más limita son más precisos.
- **Análisis de juego**: si tus FPS están clavados a los Hz del monitor (o a la mitad), te dice que es V-Sync o un límite de FPS en lugar de buscar un cuello de botella. El gráfico de tiempos de fotograma ya no esconde los tirones al resumir sesiones largas.
- **Detalles**: las tarjetas del Análisis del PC explican qué pulsar antes de medir (ya no salen vacías), las cifras no se parten entre líneas, «¿Listo para jugar?» avisa también con menos de 20 GB libres y la Ficha de tu PC muestra «sin activar» cuando no hay licencia.

## v24.0.0 · Guía ROSSIUM, Ficha de tu PC y personalización Premium

- **Nueva «Guía ROSSIUM»**: «Tu camino ROSSIUM» con los pasos que tu PC necesita y cuáles ya hiciste (analizar el PC, Chequeo 360, Escudo, Benchmark, aplicar lo recomendado, modo, perfil de juego, Autotune, BIOS, entrenamiento y directo si transmites), con el siguiente paso recomendado y su porcentaje completado. Además, «Todo lo que hace ROSSIUM»: cada sección con para qué sirve y cuándo usarla, con buscador, y preguntas frecuentes (anticheat, deshacer, key, Premium, administrador, FPS reales y soporte).
- **Nueva «Ficha de tu PC»**: todo el hardware en un solo sitio: procesador (núcleos, cachés, topología), gráficas con su VRAM real, cada módulo de RAM con su ranura, velocidad y si le falta XMP, placa y BIOS, discos y particiones, monitores con sus pulgadas, red, audio, ratón, teclado y Windows. Botones para copiarla al soporte o guardarla. Sin números de serie, direcciones MAC ni nombre del equipo.
- **Nuevo «Personaliza ROSSIUM» (Premium)**: color libre con selector de tono o código, 5 temas nuevos (Sakura, Océano, Lava, Real y Lima), 4 fuentes (Inter, Bahnschrift, Segoe UI, Cascadia), tu propia imagen de fondo con oscurecido ajustable, mira personalizada (cruz, punto, cruz con punto, círculo o T, con color, largo, grosor, separación y borde; Ctrl+Mayús+F8 desde el juego) y favoritos arriba del menú con la estrella ☆ de cada sección.

## v23.0.0 · ROSSIUM blindado, Escudo, Benchmark, nuevos entrenamientos y atajos

- **ROSSIUM blindado**: corregida una vulnerabilidad de carga de bibliotecas (si alguien dejaba una DLL falsa junto al .exe, por ejemplo en Descargas, ROSSIUM, que corre como administrador, podía cargarla). Ahora usa siempre las bibliotecas que van dentro del ejecutable, verificadas por huella SHA-256 en cada arranque y restauradas si alguien las modifica; Windows ya no busca DLL en la carpeta del programa ni en carpetas de red o de baja integridad, y prefiere siempre las de System32. Antidepuración continua (también con el programa abierto) y contador de pruebas gratuitas cifrado con DPAPI en dos lugares.
- **Nuevo «Escudo ROSSIUM»**: detecta Discord modificado para robar tu cuenta («token grabber») y lo deja como el original con copia, mineros de criptomonedas ocultos, programas ejecutándose desde carpetas temporales, activadores piratas (KMSpico, KMSAuto…), tareas programadas con comandos típicos de malware, programas de inicio sin firma digital en carpetas de usuario, puertos peligrosos abiertos a la red y la cuenta de Invitado activa. Muestra además cómo se protege ROSSIUM a sí mismo. Sus hallazgos también aparecen en el Chequeo 360.
- **Nuevo «Benchmark ROSSIUM»**: procesador con un núcleo y con todos, memoria (ancho de banda y latencia) y disco del sistema (lectura, escritura y archivos pequeños al azar, sin caché) en unos 25 segundos, con puntuación frente a un PC de referencia, explicación clara y comparación con la medición anterior. Premium: historial completo.
- **Entrenamiento**: «Reacción auditiva» (reaccionar a un sonido, como a los pasos), «Memoria visual» (secuencias cada vez más largas) y «Counter-strafe ★» (Premium: los milisegundos entre soltar A y pulsar D, para disparar quieto en CS2 y Valorant).
- **Atajos globales dentro del juego**: Ctrl+Mayús+O overlay; con Premium, Ctrl+Mayús+F9 Turbo, F10 liberar RAM, F11 tamaño del overlay y F12 Modo Streamer. Suena un pitido para confirmar. Lista en Ajustes, con aviso si otro programa usa la misma combinación.

## v22.0.0 · Centro de streaming: directos sin lag ni tirones

- **Nuevo «Centro de streaming»**: detecta tu programa de directo (OBS Studio, Streamlabs, TikTok LIVE Studio, Meld, PRISM, XSplit) y el mejor codificador de tu PC (NVIDIA NVENC, AMD AMF, Intel Quick Sync o x264), mide tu velocidad de subida real y calcula la resolución, los FPS, el bitrate y el preset ideales para Twitch, YouTube, Kick, TikTok LIVE o Facebook. Usa solo el 75 % de tu subida estable para que el directo no se corte, con AV1 en YouTube si tu tarjeta lo admite.
- **OBS en un clic (Premium)**: compara tu perfil de OBS con la configuración ideal y la aplica con OBS cerrado: resolución de salida con la proporción de tu lienzo, FPS, codificador, bitrate, CBR, fotograma clave de 2 s, audio a 48 kHz, bitrate dinámico, reconexión y prioridad por encima de lo normal. Guarda antes una copia y se puede restaurar. No toca escenas, fuentes ni la clave de transmisión.
- **Doctor del directo (Premium)**: se conecta al servidor WebSocket de OBS en tu PC y cada 2 segundos te dice si pierdes fotogramas por el render (juego usando toda la GPU), por la codificación o por la red, con el bitrate real y los FPS de OBS, y qué hacer en cada caso.
- **Modo Streamer**: al abrir tu programa de directo, OBS sube a prioridad por encima de lo normal, se mantiene el alto rendimiento enchufado, el navegador del chat y las alertas, Discord y Spotify nunca se congelan ni se cierran, y OneDrive, Dropbox, Google Drive, MEGA y torrents se pausan para no quitarte subida. Todo vuelve a la normalidad al terminar.
- **Problemas reales del directo**: detecta Wi-Fi en lugar de cable, subida inestable, bitrate de OBS más alto que tu subida, programas usando tu subida, Windows compartiendo actualizaciones, grabación en segundo plano de Game Bar, OBS sin permisos de administrador, OBS en la gráfica equivocada en portátiles con dos GPU, x264 en CPUs justas, bitrate dinámico apagado, más de 60 FPS, fotograma clave incorrecto y audio a 44,1 kHz. Y una guía de 8 casos reales de streamers con su causa y su solución.
- **Protección del directo**: aunque no uses Modo Streamer, si hay un programa de directo abierto ROSSIUM ya no congela ni cierra el navegador ni Discord desde los perfiles de juego.

## v21.0.0 · Chequeo 360, BIOS y firmware y más seguridad

- **Nuevo «Chequeo 360»**: un solo análisis revisa estabilidad (pantallazos, apagados, cierres), hardware (salud SMART y desgaste de los discos, temperatura del SSD, batería, enlaces PCIe de la tarjeta gráfica y del SSD, procesador limitado por temperatura o energía, controlador de gráficos que se cuelga), Windows (integridad del sistema con DISM y del disco), seguridad, rendimiento y BIOS. Da una puntuación de 0 a 100 por área y arregla con un clic lo que se puede arreglar: monitor a sus Hz máximos, procesador limitado en el plan de energía, Windows Update desactivado, hora desincronizada, archivo hosts, SMBv1, Modo de juego y más. Con Premium: «Arreglar todo en un clic».
- **Reparaciones de Windows** con las herramientas oficiales de Microsoft: reparar archivos del sistema (DISM + SFC), revisar y reparar el disco, análisis rápido de Defender, actualizar definiciones, sincronizar la hora y diagnóstico de memoria.
- **Nuevo «BIOS y firmware»**: ROSSIUM lee tu BIOS desde Windows y te dice qué cambiar y en qué menú de TU placa (ASUS, MSI, Gigabyte, ASRock, HP, Dell, Lenovo, Acer): RAM por debajo de su velocidad (XMP/EXPO apagado, deducido del número de pieza de tus módulos), Resizable BAR, modo UEFI/CSM, TPM, Arranque seguro, VBS, BIOS antigua, microcódigo de Intel 13.ª/14.ª gen sin la corrección «Vmin Shift» y BIOS de AM5 anteriores a la corrección de AMD de 2023. Botón para reiniciar directamente en la BIOS y enlace a la descarga oficial. ROSSIUM no cambia la BIOS por ti.
- **Más seguridad**: avisa si Windows Update está desactivado, si SMBv1 o Escritorio remoto están abiertos, si el archivo hosts desvía actualizaciones o antivirus, si hay un proxy sospechoso o programas de inicio con forma de malware. 8 ajustes nuevos: cerrar Escritorio remoto, SEHOP, WDigest, protección de LSA, firma SMB, solo NTLMv2, protección de red de Defender y escudo ASR contra ransomware y scripts.
- **Más rendimiento**: preferencia de energía de la CPU al máximo y subida de frecuencia inmediata (enchufado), agrupar servicios de Windows, y en el Perfil Pro de cada juego «Anular escalado DPI».
- **Diseño**: la barra superior ya no se parte en dos líneas y los avisos mantienen el icono junto al texto.

## v20.0.0 · ROSSIUM entiende tu PC: «Tu PC», Autotune y Perfil Pro por juego

- **Nuevo «Tu PC»**: ROSSIUM analiza tu procesador, tarjeta gráfica, RAM, disco y monitor, te dice en lenguaje claro qué nivel tiene cada uno, para qué es bueno tu equipo (eSports, AAA, streaming, edición), qué pieza lo limita, qué frena tus FPS mientras juegas y un plan de acciones ordenado por importancia.
- **Nuevo Autotune**: con tu juego abierto, ROSSIUM mide tus FPS reales y prueba uno a uno prioridad alta, temporizador de 0,5 ms, plan de alto rendimiento y los núcleos que más rinden de tu CPU. Cada ajuste se mide encendido y apagado; solo se queda lo que sube tus FPS mínimos o reduce los tirones de verdad, y se guarda en el perfil del juego. Gratis: 1 prueba. Premium: ilimitado.
- **Tarjeta para compartir**: al terminar el Autotune, crea una imagen con tu resultado (FPS mínimos, medios y tirones) para Discord, TikTok o Instagram.
- **Perfil Pro de CPU**: ROSSIUM detecta los núcleos de rendimiento P de los Intel híbridos (12.ª gen o posterior), el CCD con 3D V-Cache de los Ryzen X3D y los procesadores con varios CCD, y te deja fijar cada juego en los núcleos que más rinden.
- **Perfil Pro de GPU**: por cada juego, las opciones gráficas de Windows: GPU de alto rendimiento, optimizaciones para juegos en ventana y optimizaciones de frecuencia variable (G-Sync/FreeSync).

## v19.3.0 · Premium más completo: racha diaria, temas exclusivos, informe y canal VIP

- **Premium · Rutina diaria con racha**: cada día, 3 ejercicios nuevos de Entrenamiento (reflejos, puntería y uno extra). Se marcan solos al completarlos y cuentan tu racha de días seguidos 🔥.
- **Premium · Temas exclusivos**: Rubí, Esmeralda y Obsidiana en Ajustes → Aspecto, más una insignia **PREMIUM** dorada bajo el logo del menú.
- **Premium · Informe exportable**: guarda un informe completo de tu PC (puntuación, recomendaciones, plan de mejoras y ajustes de los 13 juegos) para verlo o imprimirlo en PDF.
- **Premium · Canal VIP en Discord**: con el rol 💎 Premium accedes a un canal exclusivo con novedades antes que nadie, sorteos y soporte prioritario.
- **Gratis vs Premium**: tabla comparativa clara en la sección Premium del programa y en rossium.xyz.

## v19.2.0 · Entrenamiento Pro, 13 juegos y rol Premium en Discord

- **Premium · Entrenamiento Pro**: dos modos nuevos. **Decisión**: dianas verdes y rojas, dispara solo a las verdes (reacción con control, como no disparar a un aliado). **Supervivencia**: dianas que se encogen y aceleran con cada acierto; aguanta hasta perder 3 vidas. Ambos guardan tu marca y tu progreso.
- **Premium · 13 juegos** en Ajustes por juego: se suman Roblox, GTA V, Overwatch 2, Rainbow Six Siege, Rocket League y EA SPORTS FC.
- **Premium · Rol 💎 Premium en Discord**: si vinculaste tu Discord, el bot te da el rol automáticamente mientras tu licencia de 7 días, 30 días, 1 año o de por vida esté vigente.
- Página Premium con acceso directo al Entrenamiento Pro y la lista completa de lo que incluye.

## v19.1.1 · Acabado dorado ROSSIUM

- **Nuevo acabado dorado**, el mismo de rossium.xyz: botones con degradado dorado, tarjetas destacadas con borde dorado, anillos y brillos en dorado sobre negro profundo.
- Incluye todo lo de la 19.1.0: ajustes por juego, plan de mejoras e historial de tu puntuación en Premium; «¿Listo para jugar?» y consejo del día para todos.
- Si prefieres otro color, cámbialo en Ajustes → Aspecto → Color de acento.

## v19.1.0 · Más Premium: ajustes por juego, plan de mejoras y tu progreso

- **Premium · Ajustes por juego**: qué poner dentro de Valorant, CS2, Fortnite, Warzone, Apex Legends, League of Legends y Minecraft, calculado para tu tarjeta gráfica, RAM, procesador y monitor (calidad, sombras, Reflex o Anti-Lag, límite de FPS, reescalado y consejos de cada juego).
- **Premium · Plan de mejoras**: qué pieza mejorar primero (SSD, RAM, monitor, gráfica, procesador…), con el impacto que tendrá y un precio aproximado en USD.
- **Premium · Tu progreso**: historial de tu Puntuación ROSSIUM con gráfica para ver cómo mejora tu PC.
- **Para todos · ¿Listo para jugar?**: el inicio revisa al momento los Hz del monitor, la RAM libre, el plan de energía o la batería, el espacio en disco, el Modo Juego de Windows y el ping, con un botón para arreglar cada cosa.
- **Para todos · Consejo del día**: un consejo nuevo cada día para ganar FPS, bajar el ping o jugar mejor, con acceso directo a la sección que lo resuelve.
- La key gratis dura 24 horas y hay nuevos precios: 1 día 0,99 · 1 mes 3,99 · 1 año 11,99 · de por vida 19,99 USD.

## v19.0.1 · Key gratis de 24 horas

- **La key gratis ahora dura 24 horas** (antes 8). Se sigue reclamando una nueva cada 24 h en el canal #reclamar-key del Discord, con tu cuenta de rossium.xyz verificada y tu Discord vinculado.
- Textos del programa actualizados a la nueva duración.

## v19.0.0 · Nuevo diseño «Núcleo», funciones Premium y más seguridad

- **Nuevo diseño «Núcleo»**: más limpio y con más espacio, menos saturado y fácil de entender. Grafito profundo con el color Iris de ROSSIUM, tarjetas amplias y redondeadas, menú lateral más claro y contenido centrado en pantallas grandes. El estilo «Negro neón» clásico sigue disponible en Ajustes → Aspecto.
- **Nueva sección Premium** para licencias de 7 días, 30 días, 1 año y de por vida: **Puntuación ROSSIUM** de tu PC (0–100, parte por parte), **recomendaciones avanzadas** (XMP/EXPO de la RAM, días sin reiniciar, plan de energía, programas de inicio, Windows 10 con CPU híbrida, SSD NVMe, monitor), **rutina Pre-partida** en un clic y **soporte prioritario**. Con key gratis ves qué incluye y cómo desbloquearlo.
- **Eliminar licencia**: en «Licencia y actualizaciones» puedes quitar tu licencia de este PC. Te pregunta «¿Seguro que quieres eliminar tu licencia?» con Sí o No y vuelve a la ventana de activación sin cerrar el programa.
- **Key gratis con cuenta verificada**: para reclamar la key en Discord necesitas tu cuenta en rossium.xyz con el correo verificado y tu Discord vinculado en Cuenta → Licencia de Optimizer.
- **Más seguridad**: el contenido Premium lo comprueba y lo entrega el servidor de rossium.xyz, así que una copia modificada no lo desbloquea; el vencimiento usa la hora del servidor.

## v18.6.1

- Mejoras internas de seguridad y estabilidad. Si tu licencia es legítima, no notarás ningún cambio.

## v18.6.0 · Optimización de gráficos NVIDIA/AMD, mejor diagnóstico y más FPS

- **Nueva sección «Gráficos»**: ROSSIUM detecta si tu tarjeta es **NVIDIA, AMD o Intel** y te muestra ajustes recomendados para ganar FPS y bajar la latencia, todos reversibles y seguros con anticheat:
  - Programación de GPU por hardware (HAGS), Modo Juego de Windows y desactivar la grabación en segundo plano (Game DVR).
  - **NVIDIA**: desactivar la telemetría en segundo plano + guía del Panel de Control (energía al máximo, baja latencia Ultra…).
  - **AMD**: desactivar ULPS (menos microtirones) + guía de Adrenalin (Anti-Lag, caché de sombreadores…).
- **Solucionador (Doctor) más completo**: ahora también avisa de **poco espacio libre en el disco de Windows** y de **poca RAM libre**, explicando por qué causan tirones y cierres y cómo arreglarlo. Sigue sin fallar aunque Windows no devuelva datos.
- **Diseño más premium**: las tarjetas tienen una sombra suave que da profundidad al estilo de vidrio.
- Más caminos para ganar FPS, bajar el ping y quitar tirones, enlazados entre Gráficos, Optimización, Latencia y Centro de juegos.

## v18.5.1 · Key por botón, más seguridad y afinado

- **Reclamo de key más fácil**: ahora la key gratis se pide en el canal **#reclamar-key** del Discord pulsando un botón (adiós al antiguo comando `/key`). El programa y la web ya te llevan ahí.
- **Protección anti-trampa de reloj**: si alguien atrasa la hora del PC para estirar una key vencida, el programa lo detecta y pide verificar la licencia en línea. No afecta a los usuarios normales.
- **Informe más completo**: el reporte para soporte ahora incluye también la asesoría de hardware (drivers, Hz del monitor, disco, RAM…), no solo los hallazgos de optimización.
- Textos afinados en todo el programa para que apunten al nuevo botón de la key.

## v18.5.0 · Diseño de vidrio, Laboratorio, Salud del hardware y más

- Nuevo diseño: ventana de **vidrio (acrylic)** translúcida con fondo animado (rejilla, destello y barra de escaneo) y tarjetas de cristal. Bajo consumo: las animaciones bajan a 5 fps en segundo plano y se apagan del todo mientras juegas.
- **Asistente** mejorado: tarjeta «Analizamos tu PC» con veredicto, **modo recomendado para ti**, aplicar todo con un clic y consejos de hardware (driver, Hz del monitor, disco…).
- **Ayuda en todo el programa**: botón «?» en cada sección y, en cada ajuste, «¿Qué es y me conviene?» con veredicto según tu PC y una ficha de **anticheat** (por qué es seguro).
- **Entrenamiento**: nueva pestaña **Calentamiento** (rutina para despertar reflejos) y la calculadora guarda tu DPI y sensibilidad para entrenar con tus cm/360° reales.
- **Modo Juego visible**: aviso «Modo Juego activo» al detectar un juego, resumen al cerrarlo y panel en vivo en el inicio. Nueva opción de perfil: **congelar navegadores de fondo** (los suspende sin cerrarlos y los reanuda al salir).
- **Modo Laboratorio**: mide un indicador antes y después de un cambio y te dice con estadística si ayuda de verdad o es placebo.
- **Salud del hardware**: desgaste y horas del SSD (SMART) y estado de la batería, con avisos honestos.
- **Análisis de juego**: además del cuello de botella, dice la **causa probable de los tirones** (shaders, carga de datos o un proceso de fondo).
- **Red**: dos ajustes nuevos (envío rápido de UDP y sin descarga de tareas TCP), avanzados y reversibles.
- Nueva **Guía** dentro del programa que explica todo y lleva a cada parte.
- Arreglos: la sección «Herramientas» y «Licencia» ya no fallan al reconstruirse; y, sobre todo, **ya no se pierde la key al reiniciar** (la lectura del hardware es más robusta y tolera que WMI vaya lento tras encender el PC).

## v18.4.1 · Arreglo de Entrenamiento

- Arreglado: las pruebas de «Entrenamiento» (reacción, puntería, pulso, teclado, clics y sondeo del mouse) mostraban el error «NoMetadataForType» al terminar y no guardaban tu marca. Ahora se guardan tu mejor marca, el historial y la gráfica de progreso.
- Los botones de Discord del programa llevan al enlace oficial discord.gg/rossium.

## v18.4.0 · Entrenamiento, ping por país y detector de problemas

- Nuevo «Entrenamiento» con pestañas: tiempo de reacción, puntería (normal, precisión y flick), pulso siguiendo un objetivo en movimiento, reacción con teclado y clics por segundo. Cada prueba guarda tu progreso con una gráfica y consejos para mejorar.
- «Mouse y monitor»: sondeo real del mouse en Hz y los Hz de tu monitor; si está por debajo de su máximo, te lo dice y abre la configuración para subirlo.
- Calculadora de sensibilidad: pasa tu sensibilidad entre CS2, Valorant, Apex, Overwatch 2, Call of Duty y más, con tus cm/360°.
- Red y ping: ping por país (Colombia, México, Panamá, Perú, Ecuador, Venezuela, Costa Rica, Guatemala, República Dominicana, Chile, Argentina, Brasil, EE. UU., Canadá y España) y a los servidores de CS2 y Dota 2 (Valve) y de Fortnite, Apex y PUBG (AWS), con la región recomendada. Muestra también tu DNS actual.
- Nueva página «Problemas y conflictos»: pantallazos azules, apagados inesperados, errores de hardware y de disco, programas que se cierran solos, dispositivos con fallos, reinicio pendiente, archivo de paginación desactivado y programas que chocan entre sí (overlays, otros optimizadores, varios RGB, VPN, dos antivirus). Cada aviso explica cómo solucionarlo.
- Nueva página «Controladores»: gráficos, red, audio y Bluetooth con su antigüedad y el enlace oficial del fabricante para actualizarlos, y aviso si la tarjeta gráfica no tiene controlador.
- Cuatro ajustes nuevos: optimizaciones VRR en ventana, sin atajo de teclas filtro, retraso de repetición del teclado mínimo y mostrar las extensiones de archivo para detectar programas falsos.

## v18.3.2 · Nuevo enlace del Discord

- Todos los botones de Discord del programa (soporte, keys con /key y redes) llevan al nuevo servidor oficial: discord.gg/V3N2bAUpKz.

## v18.3.1 · Desinstalar aplicaciones

- Nuevo apartado «Desinstalar aplicaciones»: ves todos los programas y apps de la Microsoft Store de tu PC, con su fabricante, versión, tamaño y fecha, y quitas el que quieras.
- Búsqueda por nombre o fabricante, filtro por tipo y orden por nombre, tamaño o fecha. Los programas se quitan con el desinstalador de su fabricante y ROSSIUM comprueba al final que de verdad se fue.
- Aviso antes de quitar controladores, runtimes o componentes que otros programas o juegos necesitan.
- La barra lateral ya no corta los nombres largos.

## v18.3.0 · FPS reales, pruebas de reacción y keys solo por Discord

- FPS reales en el overlay: si otro optimizador borró los registros de eventos gráficos de Windows (por eso los FPS no salían), ROSSIUM los restaura solo al medir.
- Overlay más pequeño y en tres tamaños (mini, compacto y completo), con la opacidad del fondo ajustable de 0 a 100 %. Si no tiene permisos de administrador, te ofrece reiniciarlo para medir FPS.
- Nueva página «Pruebas de reacción»: tiempo de reacción, clics por segundo, puntería con 20 dianas, sondeo real del mouse en Hz y ping a cada región de servidores de juegos. Guarda tus mejores marcas.
- Protección de Windows en el Centro de salud: antivirus, firewall, control de cuentas, arranque seguro y SmartScreen, con el botón para volver a activarlos. ROSSIUM nunca los desactiva.
- La key se pide y se renueva solo con /key en el Discord de ROSSIUM. El programa ya no renueva keys: la ventana de activación muestra si hay una versión nueva y la instala aunque no tengas key activa.
- Nueva opción «Abrir siempre como administrador» y freno de 60 s tras 5 activaciones fallidas seguidas.

## v18.2.0 · Más claro, más seguro y con el logo oficial

- Logo oficial de ROSSIUM en la barra lateral, la pantalla de carga, la activación, el icono del programa y la actividad de Discord.
- Antes de aplicar ves cada acción exacta (registro, servicios, comandos), si pide administrador o reinicio y su riesgo. Puedes cancelar a mitad sin dejar nada a medias.
- Cada ajuste muestra su estado (disponible, aplicando, aplicado, requiere reinicio, falló o restaurado), qué cambia, sus inconvenientes y cómo deshacerlo, y se puede filtrar por riesgo o por juegos.
- Historial con el detalle de cada bloque y «Deshacer» por ajuste. Nuevos perfiles de configuración: guarda, compara, exporta, importa y restaura.
- Asistente en tres pasos con nivel Conservador, Equilibrado o Personalizado, que explica por qué recomienda cada ajuste en tu equipo y excluye lo de riesgo alto.
- Centro de salud con avisos claros de temperatura, memoria, disco y frecuencia, y prueba de estabilidad de red de 60 segundos con picos y pérdidas medidos.
- Los planes automáticos ya no desactivan funciones de red ni servicios que puedes necesitar (notificaciones, zona Wi-Fi, LLMNR, Teredo…); quedan solo a mano.
- Tema claro y oscuro, navegación con teclado, textos que se ajustan al tamaño de la ventana, reparaciones con registro y reintento, y el modo Competitivo ya no pierde la pausa de Windows Update al reabrir ROSSIUM.

## v18.1.1 · Keys y juegos, corregidos

- Renovar tu key gratis vuelve a funcionar, también si cambiaste una pieza del PC o si tu licencia anterior ya no existe.
- Activar una key ya no falla con el aviso «otro equipo» cuando cambias la tarjeta de red o el disco.
- Si tu licencia se revoca o vence, el programa te lo dice al momento. Las keys se aceptan aunque las pegues con espacios o en minúsculas.
- Las licencias Premium ya no muestran el botón «Renovar», que podía cambiarlas por error por una key de 24 horas.
- ROSSIUM detecta tus juegos solo: también los que tienen anticheat (Valorant, Fortnite, Apex…), los de Steam, Epic, Riot, Xbox, EA, Ubisoft y Battle.net, y cualquier juego en pantalla completa.
- Los modos Gaming, Competitivo y Ultimate optimizan cada juego que detectan, aunque no le hayas creado un perfil.
- Centro de juegos renovado: elige el .exe, pulsa «Optimizar» y ROSSIUM ajusta la prioridad (también la nativa de Windows), la GPU dedicada y el temporizador.
- El análisis de FPS y el overlay miden tu juego y no otros programas abiertos.

## v18.1.0 · Keys y juegos corregidos

- Renovar la key gratis funciona aunque tu licencia anterior se haya borrado, aunque una pieza del PC haya cambiado o aunque la key nueva del bot siga sin pegar.
- Activar y renovar ya no fallan con «El servidor vinculó la key a otro equipo» cuando cambia la tarjeta de red o el disco (se acepta 1 de 5 piezas distintas, como en el servidor).
- Una licencia revocada, borrada o vencida se detecta al momento (antes se trataba como «sin conexión»); las keys pegadas con espacios o minúsculas se corrigen solas.
- El botón Renovar solo aparece en keys gratis: una licencia Premium ya no puede convertirse por error en una key de 24 h.
- Detección de juegos nueva: juegos con anticheat (Valorant, Fortnite, Apex…), más de 150 juegos conocidos, bibliotecas de Steam, Epic, Riot, Xbox, EA, Ubisoft y Battle.net, y cualquier juego en pantalla completa.
- Los modos Gaming, Competitivo y Ultimate optimizan solos los juegos detectados aunque no tengan perfil.
- Centro de juegos: «Elegir .exe», «Optimizar» en un clic, prioridad nativa de Windows (vale con anticheat y con ROSSIUM cerrado), GPU dedicada y sin optimizaciones de pantalla completa por juego.
- El análisis de FPS y el overlay miden el juego detectado en lugar de otro programa; la opción «overlay al detectar un juego» ahora se guarda.

## v18.0.2 · Activación sin espera infinita

- La key se lee en el hilo de la interfaz antes de iniciar la activación; corrige el error que podía dejar el botón en «Conectando…» sin mostrar resultado.
- Cada etapa de activación informa su progreso; un error inesperado vuelve a habilitar los controles y una operación atascada muestra un aviso tras 55 segundos, sin registrar la key.
- La lectura del hardware ya no espera indefinidamente la salida de PowerShell cuando otro proceso mantiene abierto el canal de salida.
- La afinidad MSI captura las opciones de la interfaz antes de trabajar en segundo plano; se evitan errores de hilo similares.
- Monitor, ping, vigilancia de juegos, avisos y reversión de pruebas evitan trabajos superpuestos en equipos lentos. El panel de actualizaciones distingue entre «última versión» y «sin conexión».

## v18.0.1 · Activación y arranque más fiables

- La activación abre la ventana principal antes de cerrar el diálogo de la key; evita que el cierre del diálogo apague el programa después de una activación correcta.
- Si falla una tarea durante el arranque, aparece la pantalla de activación con un aviso y se registra el error en lugar de quedar la carga inmóvil.
- Las bibliotecas gráficas se preparan antes de iniciar Avalonia, se recuperan si la copia local está dañada y un fallo muestra un mensaje visible.
- La licencia acepta el cambio de un componente de hardware que el servidor ya había validado, manteniendo la comprobación de firma y de equipo.
- Los intentos de conexión y respuestas HTTP de licencias se registran sin incluir keys ni tokens para facilitar el diagnóstico.

## v18.0.0 · Nuevo motor y «Negro neón»

- Programa reescrito por completo: un solo .exe compilado, que arranca más rápido y usa menos memoria. Conserva licencia, ajustes aplicados, historial, copias y preferencias de la 17.
- Vuelve el diseño «Negro neón» en blanco y negro con brillos: líneas de luz animadas, rejilla, pantalla de carga con pasos reales y siete colores de brillo.
- Modos de un clic: Normal, Eficiente, Trabajo, Enfoque, Gaming, Streaming, Competitivo y Ultimate competitivo. Cambiar de modo deshace lo que activó el anterior.
- Análisis del PC: pantallazos, apagados, errores de hardware (WHEA), disco y GPU de los registros de Windows; detector de microtirones y DPC/ISR por controlador con ETW, como LatencyMon.
- Análisis de juego: FPS, 1 % y 0,1 % bajo, tirones, microtirones y fluidez con PresentMon, más detector de cuello de botella (CPU, GPU, RAM o límite) con consejos.
- Overlay en juego con FPS, 1 % bajo, gráfica de frametime, tirones, ping, CPU, GPU, RAM y temperatura (Ctrl+Mayús+O).
- Latencia: temporizador de 0,5 ms con prueba de precisión, opciones de arranque del kernel (BCD), interrupciones MSI y afinidad IRQ por dispositivo, y prioridad persistente por programa.
- 32 ajustes nuevos (entrada, kernel, NVMe nativo, tareas programadas, red), perfiles de riesgo Seguro, Avanzado y Riesgoso con punto de restauración obligatorio, bufferbloat, auditoría de red, MTU de ruta y perfiles de juego con núcleos, modo eficiencia y 0,5 ms.

## v17.0.0 · Identidad «Núcleo»

- Nueva marca: símbolo hexagonal con R calada y núcleo cian (elegido entre tres conceptos), en versiones oscura, clara y monocroma, con variante pequeña para 16-24 px. Nuevos iconos de ventana, barra de tareas, bandeja, `.exe` y Discord (docs/marca.md).
- Nuevo sistema de diseño: temas oscuro, claro y alto contraste; seis acentos; tamaño de texto (4 niveles), densidad (3) y movimiento reducido. Contraste de texto comprobado en todos los temas. Los estados (correcto, advertencia, riesgo, error) llevan siempre icono y texto.
- Navegación reorganizada: de 23 entradas a 10 secciones (Inicio, Optimización, Juegos y FPS, Red y ping, Monitor, Diagnósticos, Mantenimiento, Historial, Licencia, Ajustes) con pestañas que recuerdan la última abierta. Barra lateral plegable (Ctrl+B) que se compacta sola en ventanas estrechas o con escalado alto. Búsqueda global (Ctrl+K), Ctrl+1…9 por sección y Ctrl+Tab entre pestañas.
- Inicio rediseñado: ilustración en vivo del flujo CPU-GPU-memoria-disco-red, lectura en palabras de la carga, puntuación explicada por categorías («no es un aumento de FPS»), indicadores con tendencia, avisos con prioridad y una única próxima acción recomendada con impacto, riesgo y permisos.
- Nuevo Monitor del sistema: series temporales de CPU, GPU, RAM, disco, red y temperatura con ejes, leyenda, valor al pasar el ratón, periodo de 1/5/15 min y vista congelable. El historial no se reinicia al navegar. Temperatura de la zona térmica ACPI cuando Windows la expone (indicando que no es el núcleo de la CPU); la del núcleo se declara no disponible en lugar de estimarse.
- Red y ping: gráfico del tiempo de cada paquete (pérdidas marcadas) y evolución guardada del mismo destino con fecha.
- Juegos y FPS: evolución de FPS medio y 1 % bajo del mismo juego, solo con capturas reales.
- Diagnósticos: problemas ordenados por prioridad con evidencia y botón a la solución, antes del inventario.
- Historial: bloques con qué cambió, cuándo y por qué, botón Deshacer por bloque y «Revertir todo» registrado (se puede deshacer).
- Licencia y actualizaciones en una pantalla: tiempo restante, renovación de la key gratis, estado y errores de actualización claros, y enlaces a TikTok (@princeofrusia), Instagram (@rossium.xyz) y Discord, también en la barra lateral, la bandeja y la búsqueda.
- Ajustes: cada opción explica qué hace; tema, acento, texto, densidad, movimiento, notificaciones de Windows, bandeja y vista previa de la presencia de Discord.
- Optimización: sin preajustes duplicados; cada ajuste muestra su riesgo y explica qué hace, cuándo ayuda, cuándo empeora y cómo se restaura.
- Se quitaron los efectos neón animados, el halo de las tarjetas y Turbo repetido (queda en la barra superior, Juegos y la bandeja).
- Correcciones: el aviso de disco con fallos fallaba al leer el nombre del disco; los textos de GPU decían «solo NVIDIA» aunque la lectura funciona con cualquier fabricante; el Inicio ya no afirma «actualizada» sin comprobarlo.

## v16.1.0

- Presencia de Discord integrada: muestra ROSSIUM Optimizer, el logo oficial, el tiempo de sesión, la sección abierta y el mismo porcentaje real de ajustes recomendados que aparece en el panel.
- Interruptor en Ajustes para activar o desactivar la presencia. No comparte keys ni datos personales y se reconecta sin bloquear el programa cuando Discord se abre más tarde.
- La presencia se limpia al salir y respeta el funcionamiento en segundo plano de la bandeja. Se añade el logo de 1024 px para la tarjeta de Discord.

## v16.0.0

- Catálogo ampliado a 191 opciones reales. Se añadieron controles de historial del portapapeles, sincronización, Spotlight, permisos de cámara, micrófono y notificaciones, protección estricta de Edge y recomendaciones de Inicio. Cada directiva nueva guarda el valor previo para restaurarlo exactamente.
- Cinco controles de energía nuevos para el plan activo: PCI Express, temporizadores de activación, cierre de tapa, ahorro de Wi-Fi y brillo adaptable. Se aplican solo a petición del usuario, indican sus riesgos y guardan el valor original del plan antes de cambiarlo.
- Interfaz de ajustes renovada: efecto visible en cada tarjeta, etiquetas de riesgo, solo manual y reinicio; explicación desplegable de cuándo puede ayudar o empeorar y de qué funciones dejarán de trabajar. Búsqueda también por funciones afectadas y resumen de cada categoría.
- Nueva página «Opciones complementarias» con 20 controles de las capturas que dependen de Windows, del juego o del controlador: DPI, ventilador, IPv6, NetBIOS, offloading, Wi-Fi, GPU y recuperación. Cada tarjeta explica el riesgo y abre el panel real correspondiente sin inventar un interruptor universal.
- Red: medición de ping, jitter y pérdida contra una IP o dominio elegido, aviso específico si hay pérdida o jitter, limpieza de caché DNS y ajuste de MTU IPv4 con copia del valor anterior y restauración.
- Overclocking: panel con uso y temperatura reales de GPU cuando el controlador los ofrece, observación de 60 segundos y picos medidos. No presenta valores de demostración como prueba de estabilidad ni cambia voltajes o frecuencias sin la herramienta del fabricante.
- Se corrigió la carga de adaptadores al abrir Red y la restauración de cambios: revertir un ajuste ya no altera otros parámetros TCP ni cambia sin motivo el plan de energía. Los ajustes de red y CPU con efectos dependientes del equipo quedan fuera de los perfiles automáticos.

## v15.0.0

- Optimizar en 1 clic (Inicio): mide tu PC, analiza con la Guía para tu objetivo y aplica solo lo recomendado con punto de restauración y modo «probar». Una pantalla «Optimizando…» muestra cada cambio y al final el resumen con tu % antes → después.
- Soluciones rápidas: eliges «Mi PC va lento», «Tengo lag», «Mi juego se traba» o «No tengo Internet» y ROSSIUM revisa RAM, CPU, inicio, discos, energía, driver, ping, Wi-Fi, descargas de Windows, DNS y latencia de controladores. Cada problema trae su botón para arreglarlo.
- Resultados reales: mide «antes» y «después» (procesos, RAM, programas de inicio, servicios, tiempo de arranque de Windows y ping) y compara con flechas y porcentajes. Imagen para compartir en Discord. Nada estimado.
- Modo Juego Turbo: libera la RAM de los programas en segundo plano (nunca de los juegos), plan de alto rendimiento, pausa las descargas de Windows y cierra los programas que elijas. Al desactivarlo (o si ROSSIUM se cierra) todo vuelve a como estaba.
- Detector de tirones (Pruebas): mide durante unos segundos la latencia de controladores (DPC e interrupciones) y te dice si algún driver está causando tirones, con consejos.
- DNS más rápido (Red): prueba Cloudflare, Google, Quad9 y AdGuard desde tu conexión y aplica el más rápido con un botón.
- Limpieza inteligente: cachés de NVIDIA, AMD, Discord, Steam y Epic, y buscador de archivos grandes y duplicados (solo muestra; tú decides qué borrar).
- Ajustes de GPU por marca (Centro de juegos): consejos para NVIDIA, AMD o Intel, abrir su panel y forzar la GPU de alto rendimiento para cada juego (reversible).
- Avisos automáticos: disco casi lleno, disco con errores, RAM al límite, un programa gastando CPU en segundo plano o driver de gráficos antiguo. Cada aviso trae su arreglo y no se repite en 12 horas (se puede apagar en Ajustes).
- Mini monitor: ventana pequeña siempre encima con CPU, GPU, RAM, ping y gráfica, para tenerla mientras juegas. Se arrastra y recuerda su sitio.
- Diseño: indicador animado en la barra lateral, brillo en las tarjetas al pasar el ratón y gráfica en vivo de la GPU en Inicio.

## v14.0.0

- Key gratis de 24 horas y renovable: cuando vence, pulsa «Renovar 24 h» al abrir ROSSIUM o en la barra superior, sin volver a Discord (o usa /key otra vez). Solo funciona en el equipo donde la activaste.
- Nuevo estilo «Negro neón»: negro y blanco con líneas de luz que recorren las tarjetas principales, brillo en el logotipo y los botones, y fondo con rejilla. El estilo azul sigue disponible en Ajustes → Estilo «Clásico», con colores neón blanco, cian o rojo.
- Pantalla de carga animada con los pasos reales del arranque (licencia, equipo, interfaz) y aparición suave de la ventana.
- Guía de optimización: eliges para qué usas el PC (Juegos, Competitivo, Streaming, Trabajo o Portátil) y ROSSIUM revisa tu equipo y todos los ajustes. Te dice qué ya tienes, qué conviene aplicar, qué conviene desactivar porque no le sirve a tu equipo y qué no se recomienda, siempre con el motivo. Aplica con el flujo normal: punto de restauración, modo «probar» e historial con Deshacer.
- 59 ajustes nuevos (178 en total): privacidad (escritura, idiomas, archivos recientes, sugerencias, telemetría de Edge, Office y NVIDIA), apagado más rápido, optimizaciones para juegos en ventana de Windows 11, prioridad de disco para juegos, sin reinicios sorpresa de Windows Update, protección contra aplicaciones no deseadas y 7 servicios poco usados. Todos reversibles.
- Como el preajuste «Óptimo» incluye los ajustes nuevos, el porcentaje de optimización puede bajar al actualizar. La Guía lo vuelve a subir en un paso.
- Activación más cómoda: detecta la key en el portapapeles, botón «Pegar», guiones automáticos, pasos visibles (equipo, servidor, guardado) y enlace directo para pedir la key gratis.
- Centro de juegos: perfil por juego con modo, prioridad y plan de energía, ruta exacta del .exe, sesión en vivo, recomendaciones según tu equipo y Modo Juego que cierra los programas con el cierre normal (como la X). Pausar la detección restaura todo al momento.

## v13.0.0

- Modo «probar»: aplica los cambios unos minutos; si no pulsas «Mantener» se revierten solos (también si cierras ROSSIUM).
- Historial de cambios con «Deshacer» por bloque en Copias y restauración.
- Funciones avanzadas desactivadas por defecto: Máximo, ajustes avanzados, Modo Juego, adaptador de red, modo portátil y prueba de calentamiento piden aceptar un aviso «bajo tu propio riesgo».
- Aviso de reinicio: indica qué cambios necesitan reiniciar Windows o el Explorador, con botón para hacerlo.
- Modo Juego: cierra los programas que elijas al abrir el juego y los reabre al salir.
- Nueva página Pruebas: detector de pérdida de velocidad de la CPU con carga (temperatura / energía) y comparación antes / después con tarjeta para compartir en Discord.
- Red: prueba de bufferbloat (ping con la red ocupada) con nota y consejo.
- Uso de GPU en vivo para AMD, Intel y NVIDIA, y velocidad real de la CPU (contadores de Windows).
- Aviso de controlador de gráficos con más de 6 meses, con el enlace oficial; la fecha del driver ya se muestra bien.
- Modo portátil automático: alto rendimiento enchufado, equilibrado con batería (opcional).
- Asistente de primer uso, tiempo restante de la licencia visible, botón de Ayuda al Discord.
- Diseño: tipografía Bahnschrift en títulos y cifras, más espacio, tarjetas con degradado y brillo al pasar el ratón, transiciones entre páginas, desplazamiento suave y % animado.
- Arranque más rápido: el ejecutable se descomprime una vez por versión y el inicio usa el último análisis guardado.
- Protección: código nativo con LTO, anti-depurador y autocomprobación contra la huella SHA-256 firmada de rossium.xyz (una copia modificada no arranca).

## v12.0.0

- Diseño nuevo: panel de inicio con tarjetas (optimización, licencia, CPU, GPU, discos, Internet y RAM en vivo), barra lateral con nombres y fondo azul con brillo violeta.
- Porcentaje de optimización real: la parte del preajuste «Óptimo» para tu equipo que ya está aplicada; sube al optimizar y baja al revertir.
- Optimización por categorías con preajustes Predeterminado / Óptimo / Máximo, «Consejo» desplegable y avisos de lo que deja de funcionar. Los cambios se marcan y se aplican juntos con «Aplicar».
- 36 ajustes nuevos (119 en total): telemetría de .NET, PowerShell, Visual Studio, CEIP e impacto de apps; Copilot y Recall; actualización automática de drivers, mapas y Tienda; personalización (modo oscuro, extensiones, barra de tareas, widgets); seguridad (reproducción automática, SMBv1, Asistencia remota).
- Red: propiedades avanzadas del adaptador con perfiles Óptimo y Baja latencia (guarda los valores originales), DNS en un clic y prueba de ping, jitter y pérdida de paquetes.
- Perfiles de juego con detección automática: prioridad del proceso y plan de alto rendimiento mientras juegas; al cerrar el juego todo vuelve como estaba.
- Aplicaciones: instala, desinstala y actualiza programas con winget (navegadores, Discord, Steam, Epic, herramientas de monitor y runtimes).
- Herramientas: SFC, DISM, restablecer la red, reparar Windows Update, componentes de Windows, modo de Windows Update, quitar apps preinstaladas, TRIM/desfragmentación y paneles clásicos.
- Los preajustes nunca incluyen ajustes peligrosos (hora UTC, reparación de Windows Update) ni preferencias personales, y se adaptan a portátiles y discos HDD.

## v11.2.1

- Corrige la activación en equipos con el reloj desfasado: antes bastaba con que el reloj del PC fuera unos segundos atrasado (o adelantado) para rechazar una key válida con «La firma o la vigencia del token no es válida». Ahora el vencimiento se comprueba con la hora del servidor.
- Mensajes de activación más claros: distingue una licencia vencida de un programa que no coincide con el servidor, y avisa si el reloj del PC está desfasado.

## v11.2.0

- La interfaz conserva fluidez: el muestreo de CPU, memoria, disco, red y GPU se ejecuta en segundo plano, evita trabajos superpuestos y consulta NVIDIA como máximo cada tres segundos.
- La búsqueda de juegos también se ejecuta en segundo plano; se puede ajustar la frecuencia del monitor y la duración habitual de cada captura.
- Los FPS de PresentMon se agrupan por aplicación para no mezclar juegos y escritorio; el cálculo en vivo consume menos trabajo por fotograma.
- PresentMon 2.6 de Intel (MIT) viene incluido y verificado por SHA-256; se corrigió la detección de parámetros de la consola 2.x.
- Las mediciones de un mismo juego pueden compararse con una referencia guardada: FPS medios, 1 % y 0,1 % bajos y tiempo de fotograma, con recomendaciones que abren las herramientas correspondientes.
- Las pantallas de resumen y rendimiento presentan un recorrido visual más claro y muestran solo resultados medidos.
- Ajustes visuales aplicados al instante: tema claro, oscuro o según Windows; cuatro acentos, tipografía, densidad y alto contraste.
- Cuando una versión firmada exige actualización, el programa muestra la nueva versión y la descarga verificada; el servidor bloquea activaciones y verificaciones de versiones anteriores.

## v11.1.0

- Diagnóstico de Internet de solo lectura: revisa adaptador, puerta de enlace, DNS y HTTPS de Rossium sin bloquear la interfaz ni enviar datos del equipo.
- Incluye acceso a la configuración de red de Windows e informe copiable que omite IP e identificadores del equipo.
- La pantalla de licencia traduce las reactivaciones aprobadas por soporte a una duración clara de dos horas.
- Reactivaciones repetibles mediante un nuevo ticket de soporte cada vez; cada key dura dos horas, queda ligada a su ticket y se vincula a un equipo al activarse.

## v11.0.0

- La activación consulta los cinco componentes del equipo en un solo proceso de PowerShell (antes podía esperar hasta 40 segundos) y muestra cada etapa mientras valida y guarda la licencia.
- Interfaz nueva con PySide6, estilo «estación de control»: barra lateral de iconos, área principal e inspector plegable con el estado en vivo.
- Paleta de comandos (Ctrl+K) para ir a cualquier sección, abrir cualquier ajuste o ejecutar acciones escribiendo.
- Diagnóstico completo con datos reales: procesador, gráficos y controlador, memoria y módulos, discos y su estado, Windows, placa base y hallazgos con acceso directo a la solución.
- Planes por objetivo (Juegos, Competitivo, Trabajo, Privacidad, Portátil) que omiten lo que perjudica a tu equipo (HDD, poca RAM, portátil, Xbox/Game Pass) y lo que afecta a la seguridad.
- Programas de inicio (como el Administrador de tareas, reversible), servicios con copia del tipo de inicio original, procesos con prioridad y cierre protegido, y limpieza con vista previa del espacio.
- Medición de FPS real con PresentMon (FPS medio, 1 % y 0,1 % bajos, tiempo de fotograma y tirones), overlay flotante de FPS y modo Focus para medir sin interferencias.
- Pruebas de CPU, memoria y disco con historial y comparación antes / después.
- Overclocking guiado: detecta y abre las herramientas oficiales del fabricante, con advertencias. ROSSIUM no cambia voltajes ni frecuencias.
- Puntos de restauración de Windows, mantenimiento programado (Programador de tareas) y reportes en PDF, HTML, CSV y JSON sin datos personales.
- Un ajuste con varios pasos que Windows acepta solo en parte se informa como «parcial» en vez de como éxito.

## v10.2.0

- La aplicación ya no pide administrador al abrir: lo pide solo al aplicar, revertir o restaurar cambios del sistema, explicando el motivo.
- Antes de aplicar o revertir un ajuste se muestra qué hace, su riesgo, dónde queda registrado y cómo deshacerlo.
- Un cambio que Windows rechaza ya no se cuenta como aplicado: el interruptor vuelve a su estado y se avisa del error.
- «Restaurar todo» revierte solo los cambios que ROSSIUM registró en este equipo.
- Actualizaciones: muestra versión instalada y disponible con sus cambios, y descarga el instalador verificando tamaño, SHA-256 y firma digital cuando la versión está firmada. Nunca lo ejecuta solo.

## v10.1.0

- Se añadió un asistente de optimización con recomendaciones basadas en el hardware detectado; omite automáticamente ajustes incompatibles con HDD o menos de 16 GB de RAM.
- Se incorporaron preferencias persistentes para tema claro/oscuro/sistema, color de acento, tipografía, densidad y alto contraste.
- Presets ahora se guardan como proyectos versionados, con validación segura e importación/exportación JSON.
- Se añadió una vista de historial con búsqueda local y exportación de informe.
- La aplicación consulta el manifiesto oficial de Rossium en segundo plano y avisa cuando hay una versión nueva; la descarga siempre se hace desde rossium.xyz.
- Los perfiles muestran progreso cancelable entre cambios, registran errores individuales y guardan el estado para restaurar/deshacer.
- La versión de la pantalla de activación y del ejecutable se deriva de una única versión de aplicación.

## v10.0.0

- La licencia se solicita antes de crear la ventana principal; su cierre detiene el arranque.
- El HWID se genera a partir de hashes SHA-256 de cinco componentes y tolera un cambio de componente cuando hay suficientes lecturas disponibles.
- El token se cifra con DPAPI en `%APPDATA%\Rossium\license.dat`.
- Se incorporaron consulta online periódica y gracia offline limitada a 72 horas.
