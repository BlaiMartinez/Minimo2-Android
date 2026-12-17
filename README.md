# Minim 2 - Android (EJ6)

## Implementado
- Botón `Forum` en la pantalla principal (`HomeActivity`) para acceder al foro.
- Llamada real a la API REST con Retrofit (`GET /forum`) mediante `ApiService.getForum()`.
- Modelo `Foro` en Android con los campos `message`, `user` y `date` para mapear la respuesta JSON.
- Visualización de los mensajes del foro en la lista de la pantalla principal, siguiendo el mismo formato que otras secciones de la app (usuario, fecha y mensaje).

## Funciona
- Al pulsar `Forum`, la app hace la petición al backend y muestra los mensajes devueltos.
- La integración sigue la estructura del proyecto (Retrofit + `ApiService` + modelo + listado en `HomeActivity`).
- Compila correctamente con `assembleDebug`.
- Probado en emulador con el backend en marcha.

LAS CAPTURAS DE EVIDENCIA ESTAN EN EL ZIP DE ATENEA
