# Changelog

Todos los cambios relevantes del proyecto deben registrarse aquí.

## 2026-07-28 — Perfil S³ actualizado para comandos HMI→EQP

- Se validó en la nueva versión de `TEST_EQP.s3n` el mapa MODBUS `00101–00121`.
- Se confirmó la corrección `00104 = HS_3092`, junto con `Silence`, `Ack`, `Reset` y el resto de señales hasta `TLB`.
- Se sustituyó el perfil usado por el HMI en `outputs/hmi_visual_prototype/S3 Profiles/TEST_EQP.s3n`.
- Se conservó la versión anterior como `TEST_EQP.backup-20260728-1427.s3n`.
- La copia instalada coincide con el archivo fuente mediante SHA-256 `7DAF106D70DC285C13F0F6CD0787C481A1387065B4E8DBA3D45BA8BC75422451`.
- No se realizó una prueba con el controlador EQP físico.

## 2026-07-28 — Simulación canvas CO₂ de LMS100 aplicada independientemente a LM6000

- Se corrigió el canvas de ambas LM6000 para recortar partículas, plume y haze contra los límites reales de sus enclosures; el humo ya no aparece sobre el skid, tubería externa, controles ni fondo.
- Se incorporó a LM6000 EQP un canvas exclusivo de humo CO₂ presurizado, alimentado por sus cuatro nozzles y gobernado únicamente por `lm6000EqpCo2Stage`.
- Se incorporó a LM6000 Allestec otro canvas exclusivo, alimentado por sus cuatro nozzles y gobernado únicamente por `allestecCo2Stage`.
- Las dos instancias usan arreglos de partículas, dimensiones, observadores y ventanas visuales de descarga separados; LMS100 conserva su canvas y estado originales.
- Se mantuvieron intactas las secuencias, bancos MAIN/RESERVE, temporizadores, dispositivos y lógica de liberación propios de cada LM6000.
- Se ocultaron los jets SVG anteriores sólo en las dos vistas LM6000 para sustituirlos por el plume/haze canvas equivalente al de LMS100.
- Prueba en navegador: EQP activó exclusivamente `lm6000-eqp-co2-smoke-canvas`; después de su reset, Allestec activó exclusivamente `lm6000-allestec-co2-smoke-canvas`; el canvas LMS100 permaneció inactivo en ambas pruebas.

## 2026-07-28 — Colores de estado y parpadeo exclusivo de strobes

- Se aplicó a TM2500 XPRESS, LM6000 EQP, LM6000 Allestec y LMS100 PA la convención visual: alarma roja, falla amarilla, supervisory naranja y normal verde.
- Se eliminaron los pulsos/parpadeos de alarmas, fallas y supervisory en badges, dispositivos de campo, topología y puntos cableados.
- Se dejó el parpadeo rojo exclusivamente en strobes/beacons activos y no silenciados.
- Se reforzó la prioridad de los colores de estado para que los estilos propios de gas, controlador o módulo no anulen el estado operacional.
- Se comprobó en navegador que al cambiar de turbina no se heredan badges de alarma ni strobes activos entre proyectos.

## 2026-07-17 — LMS100 CO2 skid/header según drawing

- Se refinó la representación LMS100 del CO2: se reemplazó el loop perimetral por una sola línea superior con ramas verticales a cuatro boquillas.
- Se elevó el header CO2 de LMS100 y se acortaron las ramas verticales para que las cuatro boquillas queden pegadas a la línea, sin tocar otras turbinas.
- Se mantuvo el enclosure LMS100 en su tamaño original y se desplazó el CO2 skid hacia la izquierda para ubicar `PSHH-3048`, `ZSC-3064` y `PSH-3057` entre el skid y la entrada al enclosure.
- Se subió el banco superior de botellas CO2 LMS100 para que tenga la misma separación visual que el banco inferior respecto al manifold.
- Se reemplazó el asset de horns `assets/audio/fire-alarm-sound.m4a` con el archivo `Fire Alarm sound.m4a` suministrado por el usuario.
- Se reemplazó el jet LMS100 tipo llama por una animación canvas propia que mide las cuatro boquillas visibles y genera partículas desde esas posiciones reales, con turbulencia, caída presurizada y llenado gradual del enclosure durante el vaciado visual de botellas.
- Se agregó una capa visual SCADA exclusiva para LMS100 PA: gradientes metálicos, sombras internas, glow moderado en tubería/devices/enclosure y mayor profundidad visual sin mover layout ni modificar lógica.
- Se agregó `icon-library.html` y `icon-library.css` como una librería/preview independiente de iconos semi-3D SVG para revisar el estilo antes de integrarlo a las pantallas de turbina.
- Se inició la familia de iconos `IR Gas Sensor` dentro de la librería con tres variantes semi-3D para comparación y selección visual.
- Se agregó un candidato `IR Gas Sensor Photo Based` basado en las fotos de referencia suministradas, sin integrarlo todavía a ninguna pantalla HMI.
- Se refinó el candidato `IR Gas Sensor Photo Based` como conversión SVG más fiel a las fotos suministradas, con barrel óptico negro, housing plateado, tapa trasera, lente superior, conector lateral, soporte y tag azul; sigue siendo solo preview de librería.
- Se generó el asset `assets/icon-library/ir-gas-sensor-photo-icon.png` como recorte PNG transparente del IR gas detector real y se agregó a la librería como candidato `IR Gas Sensor Photo Cutout`.
- Se agregó el asset `assets/icon-library/ir-gas-sensor-photo-icon-horizontal.png` desde la foto lateral `IR GAS 2.jpg`, dejando un recorte PNG transparente horizontal para uso futuro en gráficas SCADA sin orientación diagonal.
- Se agregó en LMS100 PA un preview visual no interactivo del icono horizontal `IR Gas Sensor` dentro del SVG de devices, sin `data-device`, para evaluar apariencia sin reemplazar devices ni tocar lógica.
- Se sustituyó el símbolo visual de `LMS100-BE-3000` por el recorte PNG transparente `assets/icon-library/flame-detector-photo-icon-left.png`, conservando el mismo `data-device`, hitbox y lógica.
- Se sustituyeron los símbolos visuales de `LMS100-BE-3016` y `LMS100-BE-3017` por el recorte PNG transparente del flame detector, con inclinación visual hacia arriba y sin cambiar lógica.
- Se aumentó la inclinación visual de los iconos fotográficos de `LMS100-BE-3016` y `LMS100-BE-3017`, manteniendo intactos `data-device`, hitbox, tamaño, posición y lógica.
- Se sustituyeron los símbolos visuales de `LMS100-BE-3080` y `LMS100-BE-3081` por el icono fotográfico derecho del flame detector, con mayor tamaño visual y ángulo opuesto a `BE-3000`, sin cambiar lógica.
- Se ajustó `LMS100-BE-3080` para usar el PNG rotado físicamente 40 grados en el sentido opuesto al anterior (`flame-detector-right-icon-cw40.png`), sin cambiar tamaño, posición, hitbox ni lógica.
- Se ajustó la rotación visual de `LMS100-BE-3081` a 45 grados, sin cambiar tamaño, posición, hitbox ni lógica.
- Se agregó al modo `Tools > Layout` un panel de rotación por device con slider, botones `CCW`/`CW` y reset a `0`; el ángulo se guarda junto con la posición en el layout específico de cada turbina.
- Se ajustó la rotación del editor de layout para aplicarla al símbolo del badge y no al grupo completo, manteniendo nombres/valores horizontales y fijos junto al icono.
- Se redujo la caja de los flame detector fotográficos LMS100 laterales (`BE-3000`, `BE-3016`, `BE-3017`) para compensar su PNG más lleno y alinearlos visualmente con `BE-3080`/`BE-3081`, manteniendo el tag name a la izquierda.
- Se sustituyeron los símbolos genéricos de gas en `LMS100-AE-3029`, `LMS100-AE-3030` y `LMS100-AE-3031` por el recorte PNG horizontal `ir-gas-sensor-photo-icon-horizontal.png`, manteniendo tags, valores LEL y lógica.
- Se ajustó LMS100 PA para ocultar nombres/valores de tags por defecto y mostrarlos solo al pasar el mouse sobre cada badge, manteniendo intacta la lógica de selección/activación.
- Se generó `assets/icon-library/horn-red-photo-icon.png` como recorte PNG transparente de la bocina roja suministrada y se agregó a la librería como candidato `Horn - Red Photo Cutout`, sin aplicarlo todavía a pantallas HMI.
- Se sustituyó el símbolo visual de `LMS100-YSA-3046` por `assets/icon-library/horn-red-photo-icon.png`, conservando `data-device`/lógica, y se eliminó el preview IR suelto que se había agregado solo para prueba visual.
- Se redujo el tamaño visual del horn fotográfico `LMS100-YSA-3046`, manteniendo intactos `data-device`, hitbox y lógica.
- Se extendió el icono fotográfico rojo a todos los horns de LMS100 PA (`YSA-3006`, `YSA-3046`, `YSA-3047`) sin cambiar sus `data-device`, hitboxes ni lógica.
- Se separó visualmente el CO2 skid del enclosure y se ubicaron block valve/pressure switches fuera del enclosure sobre la línea entre skid y header.
- Se agregó una clase visual LMS100 persistente para que la descarga mantenga una animación progresiva aunque el estado pase de `DISCHARGING` a `DISCHARGED`.
- Se suavizó el vaciado simultáneo de las 14 botellas y el mist CO2 LMS100 para que avance desde las boquillas sin cubrir la turbina instantáneamente.
- Se completó la representación LMS100 del sistema CO2 con conexión visual `botellas -> manifold -> SOV -> block valve -> header -> cuatro boquillas`.
- Se reemplazó la distribución LMS100 de dos boquillas por cuatro boquillas conectadas al header del enclosure, dos superiores y dos inferiores.
- Se agregaron al skid/header LMS100 los dispositivos seleccionables `SOV-3059`, `SOV-3060`, `SOV-3061`, `SOV-3062`, `ZSC-3064`, `PSHH-3048`, `PSH-3057` y `HS-3063`, usando tags del drawing.
- Se corrigieron los tags LMS100 de pressure/block valve que estaban como `PSH-3048`, `PSHH-3050` y `ZS-3064`; ahora coinciden con el drawing como `PSHH-3048`, `PSH-3057` y `ZSC-3064`.
- Se mantuvo la lógica LMS100 de descarga única: los cuatro SOV se energizan juntos después del timer de 30 segundos, sin texto ni selección MAIN/RESERVE.
- Se ejecutaron validaciones estáticas `node --check outputs\hmi_visual_prototype\app.js`, `node outputs\hmi_visual_prototype\tools\validate-architecture.js` y revisión estructural de tags/nozzles; Chrome headless no pudo generar captura por fallo/timeout del proceso en esta sesión.

## 2026-07-17 — LM6000 EQP voting/block valve y LMS100 CO2

- Se separó LM6000 EQP en flame voting 2oo3 y flame/zonas de release directo, evitando que todos los flame disparen CO2 como una sola lista.
- Se restauró el funcionamiento de `BE-6335` y `BE-6336` dentro del grupo de votación LM6000 EQP y se verificó que 1 flame active solo strobes, mientras 2 flame activan horns/strobes y timer CO2.
- Se corrigió `ZS-6364` en LM6000 EQP para aceptar el doble click gráfico `Toggle Block Valve` y bloquear la secuencia CO2 cuando está cerrado/inhibido.
- Se separó LMS100 PA en flame voting 2oo3 (`BE-3000`, `BE-3016`, `BE-3017`) y zonas directas (`BE-3080`, `BE-3081`).
- Se cambió LMS100 PA a descarga CO2 única: tras 30 segundos se energizan juntos `SOV-3059`, `SOV-3060`, `SOV-3061` y `SOV-3062`, sin lógica ni display MAIN/RESERVE.
- Se agregó el skid visual LMS100 PA con 14 botellas, tubería y boquillas, usando clases `lms100-*` aisladas.
- Se agregaron hitboxes SVG a los flame detectors LMS100 para que el doble click gráfico active el dispositivo.
- Se verificó en navegador local: LM6000 EQP 1oo3/2oo3, bloqueo por `ZS-6364`, LMS100 PA 1oo3/2oo3, `BE-3080` directo y descarga conjunta de cuatro SOV después de 30 segundos.
- Se ejecutaron `node --check outputs\hmi_visual_prototype\app.js` y `node outputs\hmi_visual_prototype\tools\validate-architecture.js`; no se probó hardware físico.

## 2026-07-17 — Corrección funcional LM6000 Allestec

- Se corrigió la creación de devices scoped de LM6000 Allestec para reutilizar las definiciones reales Allestec ya existentes, evitando que aparecieran como `Project Device` genérico.
- Se restauró el funcionamiento de doble click/acciones para manual release, thermal, flame y gas en LM6000 Allestec.
- Se limitó a LM6000 Allestec una mejora de `pointer-events` para que los badges SVG respondan al click en todo su bounding box.
- Se sincronizaron las alarmas de gas virtuales Allestec con los outputs `OUT-LOW/HIGH-GAS-*`, permitiendo que R3-R6 indiquen Low/High Gas Turbine/Generator.
- Se verificó en navegador local: gas Low sin CO2 timer, manual release con timer CO2, thermal con timer CO2, flame 1oo3 sin timer y flame 2oo3 con timer.
- Se ejecutó `node outputs\hmi_visual_prototype\tools\validate-architecture.js`; no se probó hardware físico.

## 2026-07-17 — Restauración aislada de sensores LM6000 y alineación LMS100

- Se restauraron `AE-6304D` y `AE-6304E` en LM6000 Allestec y LM6000 EQP a partir de respaldos históricos locales.
- Se reintegraron esos sensores a la lógica de gas de turbina, topology y validación de arquitectura.
- Se corrigió el mapa Allestec de salidas analógicas AO1-AO8 para cubrir A/B/C/D/E, generador y sensores IR.
- Se alinearon los botones `ACK`, `SILENCE`, `RESET` de LMS100 PA con el display del timer sin cambiar lógica ni eventos.
- Se reemplazó la alineación anterior de controles LMS100 por una banda específica `ACK | RESET | SILENCE | TIMER`, con botones visibles, ancho mínimo y verificación visual en navegador.
- Se ejecutaron validaciones estáticas de JavaScript/arquitectura y prueba visual LMS100 en navegador local; no se ejecutaron pruebas con hardware.

## 2026-07-16 — Baseline estable con Git

- Se creó y verificó una copia externa completa antes de modificar los metadatos Git.
- La carpeta `.git` vacía original se conservó en cuarentena dentro del respaldo.
- Se inicializó Git de forma segura en la rama `main`, sin configurar repositorios remotos.
- Se creó un `.gitignore` conservador para excluir archivos temporales, material de trabajo, metadatos locales y el ZIP generado.
- Se creó el baseline estable `4b6221b59623836d6c292d31e14af8bf74874dbc` con el mensaje `Baseline estable antes de nuevos cambios con Codex`.
- No se realizaron cambios funcionales en la aplicación.

## 2026-07-16 — Documentación inicial

- Se crearon `AGENTS.md`, `PROJECT_SPEC.md`, `CURRENT_STATUS.md`, `CHANGELOG.md` y `TEST_CHECKLIST.md` en la carpeta principal.
- Se documentaron la arquitectura, pantallas, navegación, almacenamiento, conexiones, comandos, pruebas y estado comprobado del proyecto.
- Se registraron incertidumbres y riesgos observados.
- No se realizaron cambios funcionales, refactorizaciones, reparaciones, cambios de diseño ni cambios de datos.
