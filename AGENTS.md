# Reglas de trabajo del repositorio

Estas reglas aplican a todo el repositorio.

1. Leer `PROJECT_SPEC.md` y `CURRENT_STATUS.md` antes de editar.
2. Identificar y comunicar los archivos que serán modificados antes de cambiarlos.
3. No modificar funciones operativas fuera del alcance solicitado.
4. No hacer refactorizaciones durante reparaciones puntuales.
5. Hacer cambios pequeños, localizados, reversibles y fáciles de verificar.
6. No borrar pantallas, rutas, funciones, archivos ni datos existentes.
7. No cambiar el diseño salvo autorización expresa.
8. No modificar la estructura de almacenamiento ni la forma de guardar información sin autorización.
9. Mantener compatibilidad con Windows, incluidos los lanzadores `.cmd`, `.bat` y PowerShell existentes.
10. Ejecutar las pruebas relevantes después de cada cambio.
11. Si una función que trabajaba deja de funcionar, detenerse y revertir únicamente el cambio causante.
12. Preservar las integraciones actuales con Web Serial, Modbus RTU/TCP y los puentes HTTP locales.
13. Tratar direcciones IP, puertos COM, IDs Modbus, mapas y perfiles S3 como configuración operacional: no alterarlos sin alcance y autorización explícitos.
14. Actualizar `CURRENT_STATUS.md` y `CHANGELOG.md` al terminar cada cambio funcional o corrección.
15. Mostrar al finalizar los archivos modificados y los resultados de las pruebas ejecutadas.
16. No declarar una tarea terminada sin verificarla.
17. No afirmar que una integración física funciona si no fue probada con el hardware correspondiente.
18. No confundir una validación estática con una prueba funcional en navegador o hardware.

## Flujo mínimo antes de editar

- Confirmar el alcance solicitado.
- Revisar el estado de trabajo y preservar cambios ajenos.
- Leer la especificación y el estado actual.
- Enumerar los archivos previstos.
- Elegir las pruebas aplicables de `TEST_CHECKLIST.md`.

## Flujo mínimo al terminar

- Ejecutar validaciones estáticas y pruebas funcionales relevantes.
- Comparar el comportamiento con `PROJECT_SPEC.md`.
- Actualizar estado y changelog.
- Informar archivos modificados, pruebas, resultados, limitaciones y cualquier prueba no ejecutada.
