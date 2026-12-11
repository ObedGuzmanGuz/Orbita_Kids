# Plan de pruebas · Monitoreo

Los datos tardan de 5 a 30 segundos en aparecer en Grafana. Periodo del dashboard: última hora.

| # | Qué hacer | Dónde se revisa | Resultado esperado |
|---|---|---|---|
| 1 | Abrir la app | App móvil: Sesiones, Teléfonos, Pantallas más visitadas | Sesiones +1; aparecen las primeras pantallas (01 · Splash, 02 · Órbita Kids Studios) |
| 2 | Esperar 1 minuto con la app abierta | Memoria de la app (MB), CPU de la app (%) | Una línea con el modelo del teléfono |
| 3 | Cerrar la app y volver a abrirla | Arranque en frío (promedio) | Un tiempo en milisegundos |
| 4 | Entrar como estudiante (demo) | Inicios de sesión por rol, Actividad en vivo | +1; rol estudiante |
| 5 | Escribir mal la contraseña (demo) | Accesos fallidos por motivo | Contraseña incorrecta +1 |
| 6 | Jugar una misión hasta Resultados | Misiones completadas, Aciertos por misión, Acciones en la app | La misión con su porcentaje |
| 7 | Hacer una actividad de Pausa Estelar | Acciones en la app | Pausa Estelar +1 |
| 8 | Cerrar sesión | Acciones en la app | Cierre de sesión +1 |
| 9 | Entrar como docente, crear grupo y publicar actividad | Acciones en la app, Inicios por rol | Grupo creado, actividad creada, rol docente |
| 10 | Explorar sin cuenta | Inicios de sesión por rol | Aparece explorar |
| 11 | Navegar por varias pantallas | Pantallas más visitadas | Nombres con su número |
| 12 | Keycloak: entrar con un usuario válido | Keycloak: Inicios exitosos, por aplicación | +1; App móvil Órbita Kids |
| 13 | Keycloak: 3 contraseñas incorrectas y un 4.º intento | Keycloak: Intentos fallidos, Motivos, Bloqueos | Contraseña incorrecta 3; bloqueo 1 |
| 14 | Modo avión con Wi-Fi apagado, usar la app y reconectar | Actividad en vivo | Lo hecho sin red llega al reconectar, sin duplicados |
| 15 | Revisar que no haya fallas | Errores de la app | 0 errores |

## Casos nuevos propuestos
| # | Qué hacer | Resultado esperado |
|---|---|---|
| 16 | Revisar Actividad en vivo y Loki | No aparecen contraseñas, correos ni respuestas escritas |
| 17 | Explorar sin cuenta | No se registra ningún nombre de usuario |
| 18 | Usar la app con Docker apagado | La app funciona normal, solo deja de verse el monitoreo |
| 19 | Provocar un error controlado | Aparece en Errores de la app con pantalla y usuario |
| 20 | Bloquear una cuenta desde la app y esperar a que termine el bloqueo | Después del tiempo se puede volver a entrar |
| 21 | Cerrar sesión con Keycloak | Cierres de sesión sube en el dashboard de Keycloak |
| 22 | Entrar como estudiante y buscar pantallas de docente | No se tiene acceso a pantallas de otro rol |
| 23 | Rotar pantalla, cambiar de app y bloquear el teléfono a mitad de misión | La app conserva el avance y no falla |
| 24 | Probar con un segundo teléfono | Teléfonos aparece como 2 |
| 25 | 10 misiones seguidas | El conteo coincide con lo jugado |
