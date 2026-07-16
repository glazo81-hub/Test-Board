# Especificación del estado actual

## Alcance comprobado

La aplicación ejecutable identificada es el prototipo **EQP Fire & Gas HMI** ubicado en `outputs/hmi_visual_prototype/`. Es una aplicación web de una sola página, orientada a Windows y navegadores de escritorio. Combina simulación visual en el navegador con comunicación opcional a equipos físicos mediante Web Serial y tres servicios Node.js locales.

El `README.md` interno la describe como “visual only”, pero el código actual contiene comunicaciones reales Modbus y persistencia local. Para describir el estado actual, esta especificación toma el código como fuente de verdad.

## Tecnologías

- HTML5: `outputs/hmi_visual_prototype/index.html`.
- CSS: `outputs/hmi_visual_prototype/styles.css`.
- JavaScript sin framework: `outputs/hmi_visual_prototype/app.js`.
- SVG y Canvas integrados en la interfaz.
- APIs del navegador: Fetch, Web Serial, Web Speech/Speech Synthesis, Audio, `localStorage` y descarga de archivos.
- Node.js, módulos estándar `http`, `net`, `child_process` y `path`, sin `package.json` ni dependencias npm observadas.
- PowerShell y lanzadores `.cmd`/`.bat` para Windows.
- Protocolos Modbus RTU y Modbus TCP; perfiles y referencias S3.
- Configuración JSON, CSV y texto.

## Archivo principal y arranque

- Punto de entrada visual: `outputs/hmi_visual_prototype/index.html`.
- Lógica principal: `outputs/hmi_visual_prototype/app.js`.
- Inicio recomendado en Windows: ejecutar `outputs/hmi_visual_prototype/START HMI - CLICK ME.cmd`.
- Inicio visual mínimo: abrir `index.html` directamente. En ese modo los `fetch` de archivos locales pueden depender de las restricciones del navegador y las comunicaciones físicas no quedan garantizadas.
- El lanzador comprueba `node`, inicia `hmi_bridge_manager.js`, solicita el inicio de los puentes y abre `index.html`.
- Detención: `STOP HMI BRIDGES - CLICK ME.cmd` finaliza procesos que escuchan en los puertos 8765, 8771 y 8780.
- Prueba física EQP RTU: `TEST EQP MODBUS RTU - CLICK ME.cmd`, que invoca `test_eqp_modbus_rtu.ps1` con COM12, 19200 baud, slave 1 y `config/eqp_on_test_modbus_map.csv`.

## Estructura de carpetas

- `.agents/`, `.claude/`, `.codex/`: metadatos/herramientas de asistencia; no forman parte del runtime HMI comprobado.
- `outputs/`: entregables y documentación técnica.
  - `hmi_visual_prototype/`: aplicación actual.
    - `index.html`, `styles.css`, `app.js`: interfaz y lógica.
    - `relay_bridge.js`: puente HTTP a Relay Module-1.
    - `io_bridge.js`: puente HTTP a módulos de entradas.
    - `hmi_bridge_manager.js`: administrador de procesos de los puentes.
    - `config/`: dispositivos, información, lógica, presentación, entrenamiento y mapas Modbus.
    - `assets/`: imágenes, audio, documentos, manuales y material de entrenamiento.
    - `S3 Profiles/`: perfiles S3 disponibles.
    - `Advanced Launchers - Backup/`: lanzadores alternativos/de respaldo.
    - `tmp_lm6000_eqp_extract/`: material extraído de referencia.
  - Otros `.md` y `.csv`: especificaciones, notas y matrices de referencia.
- `work/`: extracciones S3, texto, imágenes y recortes de trabajo.
- `tmp/`: material temporal y scripts auxiliares de preparación.

## Selección de proyecto y pantallas

La ventana inicial ofrece familias TM2500, LM6000 y LMS100, selección de modelos/proyectos y menús de aplicación. Las rutas de vista son internas; no se usa un router URL.

Proyectos/rutas visuales comprobadas:

- TM2500 XPRESS: vista principal `package-view`, dibujo `drawing-view`, topología `topology-view`.
- LM6000 EQP: principal `lm6000-view`, dibujo `lm6000-eqp-drawing-view`, topología `lm6000-eqp-topology-view`.
- LM6000 Allestec: principal `lm6000-allestec-view`, dibujo `allestec-drawing-view`, topología `allestec-topology-view`.
- LMS100 PA: principal `lms100-view`, dibujo `lms100-drawing-view`, topología `lms100-topology-view`.
- Para combinaciones sin una pantalla propia, existe `project-placeholder-view`.

Pantallas compartidas:

- `alarms-view`: alarmas.
- `events-view`: historial de eventos.
- `devices-view`: biblioteca/editor e información de dispositivos.
- `comms-view`: configuración, estado y mapas de comunicaciones.
- `reports-view`: reportes.
- `admin-view`: funciones administrativas.

## Navegación, botones y menús

La barra inferior contiene `BACK`, `MAIN`, `TOPOLOGY`, `DRAWINGS`, `ALARMS`, `EVENTS`, `DEVICES`, `COMMS`, `REPORTS` y `ADMIN`. `BACK` vuelve a la selección inicial. `showView()` activa una vista según el proyecto elegido.

Controles operativos principales comprobados:

- Selección de dispositivos y detalle de estado, valor, dirección, área y funciones.
- Modos `VIRTUAL` y `REAL` por dispositivo.
- Acciones de dispositivo y control del nivel de gas con deslizador y pasos.
- `ACK`, `SILENCE` y `PANEL RESET` en vistas principales.
- Entrenamiento: iniciar, reproducir/pausar, retroceder, avanzar y mover la línea de tiempo.
- Apertura de perfil S3 y confirmación de EQP listo.
- Edición administrativa de posiciones y guardado de layout.
- Dibujo en Canvas para LM6000 EQP: lápiz, borrador y limpieza.
- Selección/configuración de módulos de comunicaciones y guardado de mapa.
- Biblioteca de dispositivos, edición, reversión y descarga/guardado JSON.
- Ventana de información de dispositivo con cerrar, minimizar y maximizar.

Los menús superiores incluyen File, Project, Communications, Tools, Reports y Help. Algunas acciones ejecutan funciones reales (sesión nueva/reset, selección/cierre, login/logout, cambio de contraseña, navegación, edición de layouts y guardado de dispositivos); otras solo muestran estado o abren una pantalla que aún funciona como contenedor/placeholder.

## Entradas

- Clics, teclado, deslizadores, arrastre, dibujo con puntero y formularios de la interfaz.
- Selección de puerto mediante Web Serial.
- Archivos de `config/`: `devices.json`, `device-info.json`, `s3-logic.json`, `slideshow.json`, `training-timeline.json`, `training-script.txt` y mapas CSV.
- Entradas Modbus TCP desde módulos en red a través de `io_bridge.js`.
- Respuestas del módulo relay por TCP a través de `relay_bridge.js`.
- Respuestas Modbus RTU del EQP y módulo analógico por puerto serie.
- Variables de entorno de los puentes para hosts, puertos, unit ID, función y direcciones.

## Salidas

- Cambios visuales de estados, alarmas, eventos, relés, dispositivos, topología, reportes y comunicaciones.
- Audio y narración del entrenamiento.
- Descarga de JSON/reportes generados por el navegador donde lo implementa `app.js`.
- Escrituras Modbus RTU a EQP/analógico y Modbus hacia el relay físico.
- Respuestas JSON de los servicios HTTP locales.
- Datos persistidos en `localStorage`.

## Almacenamiento de datos

No se observó una base de datos de servidor. El estado base se carga desde JSON/CSV/texto. En navegador se usa `localStorage` para:

- layout general y layouts de dispositivos por proyecto;
- layout gráfico y mapa de comunicaciones Allestec;
- modo de sistema Allestec;
- dibujo Canvas LM6000 EQP;
- contraseña administrativa (valor predeterminado observado: `admin`);
- configuración serial analógica y configuración de módulos;
- offset de entrenamiento y marca de último guardado.

El guardado de bases de dispositivos/información usa integración opcional `window.eqpApp` cuando existe; de lo contrario, las funciones del navegador generan descargas. No se observó Electron ni un backend de archivos dentro de este repositorio que defina `window.eqpApp`.

## Conexiones externas y locales

- Relay Module-1: `192.168.1.200:4196` por defecto; puente local `127.0.0.1:8765`; rutas `/health`, `/relay` y `/reset`.
- I/O Module-1: `192.168.1.202:502`; I/O Module-2: `192.168.1.203:502`; puente local `127.0.0.1:8771`; rutas `/health` y `/inputs`.
- Administrador de puentes: `127.0.0.1:8780`; rutas `/health`, `/start`, `/restart` y `/stop`.
- EQP en prueba: Web Serial, COM12 indicado, 19200 8N1, slave 1.
- Módulo analógico 4–20 mA: Web Serial, COM16 indicado, 9600 8N1, slave 1 por defecto.
- Configuración declarada pero no arrancada por el administrador actual: Relay Module-2, `192.168.1.201:4196`, con URL local prevista `127.0.0.1:8766`.

## Funciones principales comprobadas en código

- Simulación por proyecto de dispositivos Fire & Gas, alarmas, reconocimiento, silencio y reset.
- Registro y representación de eventos.
- Secuencia automática de entrenamiento con controles de transporte, audio/narración y acciones simuladas.
- Biblioteca y panel de detalle de dispositivos.
- Edición y persistencia local de layouts.
- Carga con fallback interno de dispositivos, información y lógica S3.
- Configuración y visualización de comunicaciones.
- Puentes locales para relay y entradas digitales.
- Escritura/lectura Modbus RTU mediante Web Serial.
- Prueba PowerShell de sondeo Modbus RTU EQP.

## Límites de esta especificación

La existencia de código y la validez sintáctica no prueban el comportamiento completo en navegador ni con hardware. El estado de verificación se mantiene en `CURRENT_STATUS.md` y las pruebas requeridas en `TEST_CHECKLIST.md`.
