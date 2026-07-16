# Lista de verificación de regresión

Registrar para cada ejecución: fecha, equipo/navegador, proyecto, hardware conectado, resultado y evidencia. No marcar una prueba como aprobada si no fue ejecutada.

## Pruebas automáticas y estáticas

- [ ] Ejecutar `node --check outputs\hmi_visual_prototype\app.js`.
- [ ] Ejecutar `node --check outputs\hmi_visual_prototype\relay_bridge.js`.
- [ ] Ejecutar `node --check outputs\hmi_visual_prototype\io_bridge.js`.
- [ ] Ejecutar `node --check outputs\hmi_visual_prototype\hmi_bridge_manager.js`.
- [ ] Parsear todos los `outputs\hmi_visual_prototype\config\*.json` y confirmar que no hay errores.
- [ ] Comprobar que cada `src`/`href` local de `index.html` existe.
- [ ] Comprobar que cada `data-nav` tiene una vista resuelta por `showView()` para cada proyecto.
- [ ] Comprobar que los IDs usados por `getElementById` requeridos existen en `index.html`.
- [ ] Iniciar `hmi_bridge_manager.js` y confirmar JSON válido en `http://127.0.0.1:8780/health`.
- [ ] Con hardware disponible, ejecutar `TEST EQP MODBUS RTU - CLICK ME.cmd` y conservar TX, RX y resultado CRC.

No existe actualmente una suite automatizada de navegador ni un comando general `test`; agregarla requiere una tarea autorizada separada.

## Inicio y cierre en Windows

- [ ] Ejecutar `START HMI - CLICK ME.cmd` con Node.js disponible.
- [ ] Confirmar que abre la ventana inicial sin error visible de JavaScript.
- [ ] Confirmar que el administrador escucha en 8780 y que los puentes previstos escuchan en 8765 y 8771.
- [ ] Ejecutar `STOP HMI BRIDGES - CLICK ME.cmd` y confirmar que libera 8765, 8771 y 8780.
- [ ] Repetir inicio después de detener y confirmar que no quedan procesos/puertos bloqueados.

## Ventana inicial y proyectos

- [ ] Confirmar menús File, Project, Communications, Tools, Reports y Help.
- [ ] Cambiar entre familias TM2500, LM6000 y LMS100.
- [ ] Abrir TM2500 XPRESS y verificar encabezado/vista principal.
- [ ] Abrir LM6000 EQP y verificar encabezado/vista principal.
- [ ] Abrir LM6000 Allestec y verificar encabezado/vista principal.
- [ ] Abrir LMS100 PA y verificar encabezado/vista principal.
- [ ] Confirmar que `BACK` regresa a la ventana inicial.
- [ ] Confirmar el comportamiento documentado de New Session, Open Project, Save Project y Close Project.

## Navegación por proyecto

Repetir para cada proyecto:

- [ ] `MAIN` muestra la vista principal correcta.
- [ ] `TOPOLOGY` muestra la topología correcta o el placeholder previsto.
- [ ] `DRAWINGS` muestra el dibujo correcto o el placeholder previsto.
- [ ] `ALARMS` abre la tabla de alarmas.
- [ ] `EVENTS` abre el historial.
- [ ] `DEVICES` abre la biblioteca.
- [ ] `COMMS` abre comunicaciones y su perfil correcto.
- [ ] `REPORTS` abre reportes.
- [ ] `ADMIN` abre administración.
- [ ] Solo una vista y un botón de navegación quedan activos a la vez.

## Simulación de dispositivos y alarmas

- [ ] Seleccionar cada tipo de dispositivo y verificar tag, tipo, dirección, estado, valor y área.
- [ ] Ejecutar las acciones disponibles de gas, llama, calor, entradas y salidas.
- [ ] Mover el nivel de gas por debajo, en y por encima de los setpoints y verificar estados/alarmas.
- [ ] Confirmar que `ACK` reconoce alarmas sin borrar indebidamente la condición activa.
- [ ] Confirmar que `SILENCE` silencia las salidas previstas.
- [ ] Confirmar que `PANEL RESET` devuelve condiciones reiniciables al estado esperado.
- [ ] Confirmar que inhibiciones bloquean la liberación cuando corresponda.
- [ ] Confirmar el conteo, ticker y tabla de alarmas.
- [ ] Confirmar que las acciones agregan entradas correctas al historial de eventos.
- [ ] Confirmar aislamiento de estado entre proyectos con tags repetidos.

## Entrenamiento

- [ ] Iniciar `TRAINING` y confirmar reset inicial, navegación y primera etapa.
- [ ] Probar PLAY/PAUSE, REV, FWD y deslizador de progreso.
- [ ] Confirmar título, número de paso y acción del dispositivo en cada transición.
- [ ] Confirmar narración/audio cuando el navegador lo permite.
- [ ] Finalizar la secuencia y confirmar retorno al modo manual esperado.
- [ ] Cambiar y persistir el offset de entrenamiento desde administración.

## Administración, datos y persistencia

- [ ] Confirmar login con el estado actual y logout a modo solo lectura.
- [ ] Confirmar que funciones administrativas quedan bloqueadas sin login.
- [ ] Cambiar contraseña solo en un entorno de prueba y confirmar persistencia tras recarga.
- [ ] Editar un dispositivo, aplicar y revertir; verificar que no cambia otros dispositivos.
- [ ] Guardar/descargar JSON y validar que el archivo resultante se puede parsear.
- [ ] Editar, guardar y recargar el layout de cada proyecto.
- [ ] Probar reset de layout y confirmar que solo elimina las claves previstas.
- [ ] Dibujar, borrar, recargar y limpiar el Canvas LM6000 EQP.
- [ ] Editar/guardar el mapa Allestec y confirmar persistencia.
- [ ] Confirmar que `devices.json`, `device-info.json` y `s3-logic.json` cargan; forzar fallo solo en una copia de prueba para verificar fallback.

## Comunicaciones sin hardware

- [ ] Confirmar que COMMS muestra los perfiles, módulos, direcciones y parámetros actuales.
- [ ] Confirmar que un bridge no disponible produce estado de error manejado y no bloquea la interfaz.
- [ ] Consultar rutas desconocidas de cada bridge y confirmar respuesta JSON 404.
- [ ] Confirmar que `/start`, `/restart` y `/stop` reportan estado coherente.

## Comunicaciones con hardware autorizado

- [ ] Relay Module-1: verificar `/health`, activación por tag, canal físico correcto y `/reset`.
- [ ] I/O Module-1: verificar lectura DI11–DI18 y correspondencia física.
- [ ] I/O Module-2: verificar lectura DI11–DI18 y correspondencia física.
- [ ] EQP COM12: verificar conexión 19200 8N1/slave 1, CRC y escritura/lectura prevista.
- [ ] Módulo analógico COM16: verificar 9600 8N1/slave 1, 0%=4 mA y 100%=12 mA con instrumento calibrado.
- [ ] Confirmar que desconexión, timeout y reconexión no dejan la UI en estado falso de conectado.
- [ ] Confirmar que el modo Virtual no energiza salidas físicas no solicitadas.
- [ ] Confirmar que el modo Real exige y muestra el perfil S3 esperado.

## Regresión visual

- [ ] Revisar a 1920×1080 en Chrome o Edge, preferiblemente pantalla completa.
- [ ] Confirmar que no hay solapamientos, cortes, scroll inesperado ni elementos fuera de pantalla.
- [ ] Confirmar que SVG, imágenes, PDFs enlazados, audio e iconos cargan.
- [ ] Confirmar que estados normal, trouble, low gas, high gas, fire y active conservan color y legibilidad.
- [ ] Comparar capturas de las cuatro vistas principales antes/después de cualquier cambio visual autorizado.

## Criterio de cierre

- [ ] Todas las pruebas relevantes al cambio fueron ejecutadas.
- [ ] No falló ninguna función previamente operativa.
- [ ] Las pruebas no ejecutadas y su motivo están declarados.
- [ ] `CURRENT_STATUS.md` y `CHANGELOG.md` están actualizados.
- [ ] Se informaron archivos modificados y resultados exactos.
