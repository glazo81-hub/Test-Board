# Changelog

Todos los cambios relevantes del proyecto deben registrarse aquí.

## 2026-07-17 — LMS100 CO2 skid/header según drawing

- Se refinó la representación LMS100 del CO2: se reemplazó el loop perimetral por una sola línea superior con ramas verticales a cuatro boquillas.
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
