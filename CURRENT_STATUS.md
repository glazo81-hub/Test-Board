# Estado actual

Fecha de inspección inicial: 2026-07-16.

Actualización 2026-07-28 — perfil S³ MODBUS HMI→EQP:

- El perfil activo `outputs/hmi_visual_prototype/S3 Profiles/TEST_EQP.s3n` fue sustituido por la versión actualizada suministrada.
- El contenido guardado incluye las fuentes MODBUS `00101–00121` y confirma `00104 = HS_3092`.
- La versión anterior se conserva como `TEST_EQP.backup-20260728-1427.s3n` en la misma carpeta.
- La copia instalada fue verificada contra la fuente con SHA-256 `7DAF106D70DC285C13F0F6CD0787C481A1387065B4E8DBA3D45BA8BC75422451`.
- Queda pendiente probar la escritura MODBUS completa con el EQP físico.

Actualización 2026-07-28 — simulación CO₂ independiente LM6000:

- El motor canvas de cada LM6000 calcula los rectángulos visibles de sus enclosures y aplica una máscara `clip()` por frame; partículas, plume y haze quedan contenidos dentro de turbina/generador.
- Validación visual en Allestec confirmó humo contenido exactamente entre los bordes de ambos enclosures, sin contaminación visual del skid, tuberías externas, controles o fondo.
- LM6000 EQP y LM6000 Allestec ahora reproducen el plume, partículas, turbulencia y haze progresivo de la simulación canvas LMS100.
- LM6000 EQP usa `lm6000-eqp-co2-smoke-canvas`, la clase de liberación `lm6000-eqp-co2-release-active` y el estado existente `lm6000EqpCo2Stage`.
- LM6000 Allestec usa `lm6000-allestec-co2-smoke-canvas`, la clase `lm6000-allestec-co2-release-active` y el estado existente `allestecCo2Stage`.
- Cada inicialización crea un cierre independiente con su propio arreglo de partículas, ventana visual, medición de nozzles y `ResizeObserver`; LMS100 conserva su instancia separada.
- Las secuencias operacionales MAIN/RESERVE, temporizadores, tags, salidas y condiciones de liberación de cada LM6000 no fueron mezcladas ni reemplazadas.
- Prueba funcional local: EQP completó su pre-descarga y activó sólo su canvas con Allestec/LMS100 en opacidad 0; después del reset EQP, Allestec completó su voto 2oo3 y pre-descarga, activando sólo su canvas con EQP/LMS100 en opacidad 0.
- Se verificó visualmente humo presurizado desde cuatro nozzles y llenado progresivo en LM6000 Allestec.
- No se probó hardware físico; la lógica de simulación se validó en modo virtual.

Actualización 2026-07-28:

- TM2500 XPRESS, LM6000 EQP, LM6000 Allestec y LMS100 PA usan alarma roja fija, falla amarilla fija, supervisory naranja fijo y normal verde fijo.
- Únicamente los dispositivos tipo strobe/beacon activos y no silenciados reciben la clase animada `strobe-flash`; su pulso permanece rojo en ambas fases.
- Se retiraron las animaciones visuales de alarma, falla y supervisory de badges, dispositivos de campo, topología y puntos cableados.
- Se mantuvo el aislamiento existente por proyecto/turbina; la navegación en navegador confirmó cero badges de alarma y cero strobes activos heredados al entrar a cada turbina.
- Validación: `node --check outputs\hmi_visual_prototype\app.js` y `node outputs\hmi_visual_prototype\tools\validate-architecture.js` aprobadas.
- Prueba funcional en navegador local: TM2500 confirmó falla amarilla fija, supervisory naranja fijo, alarma roja fija y strobe rojo animado; LM6000 EQP, LM6000 Allestec y LMS100 confirmaron falla amarilla fija y ausencia de estado heredado al cambiar de turbina.
- No se probó hardware físico; este cambio es exclusivamente de representación visual y clasificación de estados.

Actualización 2026-07-17:

- Rama de trabajo actual: `fix/eqp-lms100-logic-co2-layout`.
- LMS100 PA: se refinó la visual CO2 para usar una sola línea superior cercana al enclosure, con cuatro ramas verticales a boquillas, eliminando el loop perimetral anterior.
- LMS100 PA: se elevó la línea principal de CO2 y se acortaron las ramas verticales para que las cuatro boquillas queden pegadas visualmente al header, manteniendo el ajuste aislado a LMS100.
- LMS100 PA: se mantuvo el enclosure en su tamaño original y se desplazó el CO2 skid hacia la izquierda para que `PSHH-3048`, `ZSC-3064` y `PSH-3057` queden ubicados entre el skid y el enclosure sobre la línea de CO2.
- LMS100 PA: se subió el banco superior de botellas CO2 para igualar la separación visual del banco inferior respecto a su manifold.
- Audio HMI: el asset de horns `assets/audio/fire-alarm-sound.m4a` fue reemplazado por el archivo `Fire Alarm sound.m4a` suministrado por el usuario.
- LMS100 PA: la descarga CO2 ahora usa un motor canvas aislado que mide las cuatro boquillas visibles y genera partículas desde esas posiciones reales, con humo presurizado, turbulencia y llenado gradual del enclosure durante el vaciado visual de botellas; se desactivaron los puffs SVG LMS100 anteriores.
- LMS100 PA: se agregó una capa visual SCADA aislada a la pantalla LMS100 con gradientes metálicos, sombras internas, glow moderado en enclosure/tubería/devices y profundidad visual sin mover elementos ni tocar la lógica.
- Librería visual: se agregó `outputs/hmi_visual_prototype/icon-library.html` como tablero independiente para revisar candidatos de iconos semi-3D SVG antes de aplicarlos a las pantallas HMI.
- Librería visual: se inició la familia `IR Gas Sensor` con tres candidatos SVG semi-3D (`A`, `B`, `C`) para aprobación visual antes de integrarlos a los tags reales.
- Librería visual: se agregó un candidato `IR Gas Sensor Photo Based` inspirado en las fotos suministradas, con barrel negro, housing plateado, lente/puerto superior, conector y tag azul.
- Librería visual: se refinó `IR Gas Sensor Photo Based` como conversión SVG más fiel a las fotos suministradas, manteniendo barrel óptico negro, housing plateado, tapa trasera, lente superior, conector lateral, soporte y tag azul; no se integró todavía a pantallas HMI.
- Librería visual: se generó `assets/icon-library/ir-gas-sensor-photo-icon.png` como recorte PNG transparente del IR gas detector real y se agregó a `icon-library.html` como candidato `IR Gas Sensor Photo Cutout`.
- Librería visual: se agregó `assets/icon-library/ir-gas-sensor-photo-icon-horizontal.png` desde la foto lateral `IR GAS 2.jpg` para tener un recorte PNG transparente horizontal que no quede atravesado al usarlo en gráficas SCADA.
- LMS100 PA: se agregó un preview visual no interactivo del icono horizontal `IR Gas Sensor` dentro del SVG de devices LMS100, sin `data-device`, sin reemplazar devices ni modificar lógica.
- LMS100 PA: `BE-3000` conserva su `data-device` y lógica, pero su símbolo visual `#icon-flame` fue sustituido por el recorte PNG transparente `assets/icon-library/flame-detector-photo-icon-left.png`.
- LMS100 PA: `BE-3016` y `BE-3017` también conservan `data-device`/hitbox/lógica, pero usan el recorte PNG transparente del flame detector con inclinación visual hacia arriba.
- LMS100 PA: se aumentó solo la inclinación visual de los iconos fotográficos de `BE-3016` y `BE-3017`; no se cambiaron posición, tamaño, `data-device`, hitbox ni lógica.
- LMS100 PA: `BE-3080` y `BE-3081` conservan `data-device`/hitbox/lógica, pero ahora usan el icono fotográfico derecho del flame detector con mayor tamaño visual y ángulo opuesto a `BE-3000`.
- LMS100 PA: se ajustó `BE-3080` para usar el PNG rotado físicamente 40 grados en el sentido opuesto al anterior (`flame-detector-right-icon-cw40.png`), manteniendo intactos tamaño, posición, hitbox y lógica.
- LMS100 PA: se ajustó solo la rotación visual de `BE-3081` a 45 grados, manteniendo intactos tamaño, posición, hitbox y lógica.
- Editor de layout: se agregó un panel de rotación visible solo al activar `Tools > Layout` para que el operador pueda seleccionar un device, rotarlo con slider/botones y guardar `x/y/rotation` por proyecto sin modificar lógica de alarmas.
- Editor de layout: la rotación configurada ahora se aplica a los símbolos dentro del badge, no al grupo completo; los nombres/valores SVG quedan horizontales y fijos junto al icono.
- LMS100 PA: los flame detectors fotográficos `BE-3000`, `BE-3016` y `BE-3017` se redujeron para compensar que su PNG lateral ocupa más área visible, igualando su escala aparente con `BE-3080`/`BE-3081`; el tag name permanece a la izquierda.
- LMS100 PA: `AE-3029`, `AE-3030` y `AE-3031` conservan sus tags/valores/lógica, pero ahora usan el recorte PNG horizontal `ir-gas-sensor-photo-icon-horizontal.png` de la librería visual como símbolo IR gas detector.
- LMS100 PA: los nombres/valores de tags en la gráfica se ocultan por defecto y aparecen al pasar el mouse sobre cada badge, sin cambiar `data-device`, hitboxes ni lógica de un click/doble click.
- Librería visual: se generó `assets/icon-library/horn-red-photo-icon.png` como recorte PNG transparente de la bocina roja suministrada y se agregó a `icon-library.html` como candidato `Horn - Red Photo Cutout`; no se aplicó a pantallas HMI.
- LMS100 PA: `YSA-3046` conserva su `data-device`/lógica, pero su símbolo visual `#icon-horn` fue sustituido por el recorte PNG transparente `assets/icon-library/horn-red-photo-icon.png`; también se retiró el preview IR suelto que no representaba un device.
- LMS100 PA: se redujo el tamaño visual del horn fotográfico `YSA-3046` sin cambiar `data-device`, hitbox ni lógica.
- LMS100 PA: los horns `YSA-3006`, `YSA-3046` y `YSA-3047` ahora usan el mismo recorte PNG transparente `assets/icon-library/horn-red-photo-icon.png`, manteniendo sus `data-device`, hitboxes y lógica.
- LMS100 PA: el CO2 skid quedó más separado del enclosure; `ZSC-3064`, `PSHH-3048` y `PSH-3057` se muestran fuera del enclosure sobre la línea entre skid y header.
- LMS100 PA: el vaciado de las 14 botellas y el mist CO2 usan animación progresiva aislada por clases LMS100, con descarga desde boquillas y cobertura parcial/transparente de la turbina.
- LMS100 PA: se completó el sistema visual CO2 del skid/header según el drawing `LMS100.pdf` páginas 1, 10 y 15: 14 botellas, manifold común, cuatro SOV, block valve `ZSC-3064`, pressure switches `PSHH-3048`/`PSH-3057`, purge acknowledge `HS-3063`, header superior y cuatro boquillas conectadas.
- LMS100 PA: se corrigieron los tags CO2 que no coincidían con el drawing (`ZS-3064`, `PSH-3048`, `PSHH-3050`) a `ZSC-3064`, `PSHH-3048` y `PSH-3057`.
- LMS100 PA: se conserva la lógica de descarga única; `SOV-3059`, `SOV-3060`, `SOV-3061` y `SOV-3062` se activan juntos después del timer de 30 segundos y la interfaz no muestra MAIN/RESERVE para esa representación.
- Validación de esta corrección: `node --check outputs\hmi_visual_prototype\app.js`, `node outputs\hmi_visual_prototype\tools\validate-architecture.js` y revisión estructural de HTML/JS confirmando 4 nozzles, tags nuevos presentes y tags LMS100 antiguos ausentes.
- Limitación de esta corrección: se intentó generar captura con Chrome headless, pero Chrome falló/agotó tiempo por GPU/sandbox en esta sesión; queda pendiente revisión visual manual en navegador.
- LM6000 EQP: se separó la lógica de flame voting 2oo3 (`BE-6300`, `BE-6335`, `BE-6336`) de los flame/zonas de descarga directa (`BE-6302`, `BE-6311`).
- LM6000 EQP: `ZS-6364` ahora responde al doble click gráfico `Toggle Block Valve` y bloquea explícitamente el arranque de CO2 si la válvula está cerrada/inhibida.
- LMS100 PA: se separó la votación 2oo3 de turbine flame (`BE-3000`, `BE-3016`, `BE-3017`) de las zonas directas `BE-3080` y `BE-3081`.
- LMS100 PA: la secuencia CO2 deja de usar MAIN/RESERVE; después del retardo de 30 segundos energiza `SOV-3059`, `SOV-3060`, `SOV-3061` y `SOV-3062` juntos.
- LMS100 PA: se agregó skid visual de CO2 con 14 botellas (7+7 visuales), tubería y dos boquillas; el display ahora indica `CO2 bank`, `CO2 pre-discharge`, `DISCHARGING`/`DISCHARGED` sin texto main/reserve.
- LMS100 PA: se agregaron hitboxes SVG a los flame detectors para que el doble click gráfico active correctamente `BE-3000`, `BE-3016`, `BE-3017`, `BE-3080` y `BE-3081`.
- Validado en navegador local servido por `http://127.0.0.1:8899/`: LM6000 EQP con 1 flame activa solo strobes y deja timer `READY`; con 2 flame activa horns/strobes y timer `00:30`; `ZS-6364` cerrado deja `co2-flow-blocked` y bloquea timer. LMS100 PA con 1 turbine flame activa solo strobes; con 2oo3 activa horns/strobes y timer; `BE-3080` activa descarga directa; tras 30 segundos los cuatro SOV LMS100 quedan activos y las 14 botellas se muestran vaciadas.
- Se ejecutó `node --check outputs\hmi_visual_prototype\app.js` y `node outputs\hmi_visual_prototype\tools\validate-architecture.js`.
- No se verificó con hardware físico en esta actualización.
- Observación de prueba: el navegador/instrumentación reportó un error externo `MutationObserver.observe` sin referencia a archivos del prototipo; no existe `MutationObserver` en `outputs\hmi_visual_prototype`.
- Rama previa usada para corrección Allestec: `fix/turbine-logic-and-layout`.
- Se restauraron los sensores de gas `AE-6304D` y `AE-6304E` en LM6000 Allestec y LM6000 EQP usando implementación histórica encontrada en respaldos locales del repo GitHub del 2026-07-13.
- En Allestec, el mapa de 4-20 mA vuelve a asignar AO1-AO8 como `AE-6304A`, `AE-6304B`, `AE-6304C`, `AE-6304D`, `AE-6304E`, `AE-6313`, `AE-3029`, `AE-3030`.
- En LMS100 PA, los botones `ACK`, `SILENCE`, `RESET` se alinearon verticalmente con el display de timer sin cambiar IDs ni listeners.
- Se corrigió la lógica de LM6000 Allestec para que los devices scoped usen sus definiciones reales Allestec, no el fallback genérico `Project Device`; esto restaura funciones, doble click y acciones de gas/fire/manual/thermal.
- En LM6000 Allestec, los badges SVG ahora aceptan click en todo su bounding box dentro de la vista Allestec, evitando que algunos tags de gas no respondan si el click cae entre texto e icono.
- En LM6000 Allestec virtual, las alarmas de gas sincronizan los outputs `OUT-LOW/HIGH-GAS-*` para que R3-R6 reflejen Low/High Gas Turbine/Generator y vuelvan a normal con reset/normalización del gas.
- Se agregó validación estática para evitar que `AE-6304D` y `AE-6304E` desaparezcan de LM6000 Allestec o LM6000 EQP.
- Validado con `node --check outputs\hmi_visual_prototype\app.js` y `node outputs\hmi_visual_prototype\tools\validate-architecture.js`.
- Se verificó LM6000 Allestec en navegador local servido por `http://127.0.0.1:8899/`: `HS-6308` inicia timer CO2, `AE-6304A` activa Low Gas Turbine/R3 sin timer CO2, reset limpia R3, `TS-6303` inicia timer CO2, y la votación `BE-6300`/`BE-6302` arranca timer solo con dos flame detectors activos.
- No se verificó con hardware físico en esta actualización.
- Corrección visual adicional LMS100 PA: los controles `ACK`, `RESET`, `SILENCE` y el timer CO2 se agruparon en una banda específica de LMS100 para evitar recorte/compresión. Se verificó visualmente en navegador local servido por `http://127.0.0.1:8899/` a 1920×1080, 1679×1049 y 1100×720. Captura guardada en `outputs/hmi_visual_prototype/lms100-controls-final.png`.

Clasificación basada en lectura completa de los archivos fuente ejecutables, validación estática de JavaScript/JSON y revisión de lanzadores. No se conectó hardware y no se modificó código funcional.

## FUNCIONANDO

- Git está operativo en la rama `main`. El baseline estable inicial corresponde al commit `4b6221b59623836d6c292d31e14af8bf74874dbc`.
- Los archivos `app.js`, `relay_bridge.js`, `io_bridge.js` y `hmi_bridge_manager.js` pasan `node --check`.
- `devices.json`, `device-info.json`, `s3-logic.json`, `slideshow.json` y `training-timeline.json` se parsean como JSON válido.
- Existe un punto de entrada HTML con CSS y JavaScript enlazados.
- La navegación interna está implementada para selección inicial, barra inferior y vistas específicas por proyecto.
- Están implementadas en código la simulación de dispositivos, alarmas, eventos, ACK, SILENCE, RESET, selección Virtual/Real y entrenamiento.
- La carga de dispositivos, información y lógica S3 dispone de fallback cuando falla `fetch`.
- La persistencia de layouts, mapas, preferencias seriales, modo, dibujo y contraseña está implementada con `localStorage`.
- Existen lanzadores compatibles con Windows para iniciar/detener puentes y probar Modbus RTU.
- Los servicios Node.js exponen rutas HTTP locales y manejan errores como respuestas JSON.

## PARCIALMENTE FUNCIONANDO

- `Save Project` llama al guardado de dispositivos, pero el texto de interfaz indica almacenamiento editable en una futura aplicación Electron; sin `window.eqpApp`, el flujo queda limitado a comportamiento del navegador/descarga.
- Las cargas por `fetch("./config/...")` tienen fallback, pero abrir `index.html` como `file://` puede impedir algunas cargas según el navegador. El propio código pide localhost para Web Serial, mientras el lanzador abre el archivo directamente.
- Reports, Help, Manuals, Import Drawings y varias acciones de menú navegan a pantallas existentes, pero parte de su contenido se declara explícitamente como placeholder o “ready”.
- La comunicación física está implementada, pero no fue verificada sin relay, módulos I/O, EQP, adaptadores RS485 y configuración de red/COM.
- La integración `window.eqpApp` está contemplada, pero no se encontró su implementación en el repositorio.
- El README interno está desactualizado: afirma que no hay Modbus, almacenamiento ni comunicación real, aunque el código sí los contiene.

## NO FUNCIONANDO

- La referencia inicial `assets/slideshow/tm2500_xpress_power_plant.avif` de `index.html` apunta a un archivo inexistente. `slideshow.json` puede reemplazar posteriormente la imagen, pero la referencia HTML inicial está rota.
- Relay Module-2 declara `127.0.0.1:8766`, pero no existe un proceso relay2 en `hmi_bridge_manager.js`; el administrador solo gestiona `relay1` e `io`.

## PENDIENTE

- Ejecutar una prueba visual completa en Chrome/Edge a 1920×1080.
- Verificar cada proyecto y cada ruta de la barra inferior.
- Verificar todos los controles y acciones con datos reales del navegador.
- Confirmar el comportamiento de abrir directamente por `file://` frente a servir por localhost.
- Probar Web Serial en navegador compatible.
- Probar COM12/EQP y COM16/módulo analógico con hardware.
- Probar los endpoints contra Relay Module-1 y ambos módulos I/O reales.
- Verificar perfiles S3 con la aplicación S3 externa correspondiente.
- Determinar el alcance previsto de Electron/`window.eqpApp`.
- Agregar pruebas automatizadas de interfaz; no se encontró framework ni suite de tests web.
- Revisar funcionalmente los menús que actualmente solo muestran mensajes o contenedores placeholder.

## NO MODIFICAR

- Formato y contenido de `config/devices.json`, `device-info.json`, `s3-logic.json`, mapas CSV y perfiles S3 sin autorización.
- Claves existentes de `localStorage` o su estructura.
- Direcciones IP, puertos TCP/HTTP, COM, baud rate, slave IDs y mapas Modbus sin prueba y autorización.
- Rutas/vistas, identificadores DOM, nombres de proyecto y etiquetas de dispositivos.
- Secuencias de alarmas, lógica de liberación, inhibición, ACK, SILENCE y RESET.
- Lanzadores Windows y puentes locales salvo que el cambio solicitado los incluya expresamente.
- Diseño, SVG, Canvas, posiciones y recursos visuales existentes.

## Errores y riesgos observados

- La contraseña administrativa predeterminada `admin` forma parte del prototipo actual y debe cambiarse antes de publicar el repositorio o utilizar el sistema en producción.
- El lanzador y el mensaje de Web Serial no coinciden sobre `file://` frente a localhost.
- La contraseña administrativa se guarda en `localStorage` y tiene `admin` como valor predeterminado; es apropiado tratarlo como prototipo, no como control de seguridad robusto.
- Los servicios locales permiten CORS `*`; amplía el acceso desde páginas del equipo al puente local.
- Los servicios dependen de direcciones de red fijas por defecto y timeouts de 2500 ms.
- No hay pruebas automatizadas de regresión del HMI ni `package.json` con comandos de test.
- El repositorio Git local quedó inicializado de forma segura y dispone de un baseline verificable; todavía no tiene ningún repositorio remoto configurado.
