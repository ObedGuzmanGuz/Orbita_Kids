# Resultados · Ronda del 7 y 8 de diciembre de 2026

Teléfono 2303CRA44A · modo demo (casos 12 y 13 con Keycloak) · Tester: (tu nombre)

Documento con capturas: `2026-12-08-monitoreo.docx` (agrégalo a esta carpeta).
Video del caso 14: (enlace de Drive)

## Resumen
De 15 casos: 13 cumplen, 1 en implementación (caso 7) y 1 con evidencia en video (caso 14).

| # | Prueba | Resultado obtenido | Estado |
|---|---|---|---|
| 1 | Abrir la app | Sesiones 2, Teléfonos 2, 6 pantallas vistas | Cumple |
| 2 | Memoria y CPU | Gráficas con línea del modelo 2303CRA44A | Cumple |
| 3 | Arranque en frío | 7 ms | Cumple |
| 4 | Entrar como estudiante | Rol estudiante con 3 inicios de sesión | Cumple |
| 5 | Contraseña incorrecta | contrasena_incorrecta: 4 | Cumple |
| 6 | Jugar una misión | 7 misiones iniciadas y 7 completadas | Cumple |
| 7 | Pausa Estelar | La sección se ve en la app; el registro en Grafana está en implementación | En implementación |
| 8 | Cerrar sesión | sesion_cerrada: 7 | Cumple |
| 9 | Docente: grupo y actividad | grupo_creado 1, actividad_creada 3, docente 3 | Cumple |
| 10 | Explorar sin cuenta | explorar: 1 | Cumple |
| 11 | Navegar por pantallas | 10 pantallas con su número | Cumple |
| 12 | Keycloak: inicio exitoso | App móvil Órbita Kids: 33 | Cumple |
| 13 | Keycloak: bloqueo | Desde el navegador: Prometheus registra 3 contraseñas incorrectas; 1 bloqueo | Cumple |
| 14 | Modo avión | Evidencia en video | Ver video |
| 15 | Errores de la app | 0 errores | Cumple |

## Observaciones
- El caso 13 se hizo desde el navegador de la laptop, no desde la app.
- verificar.bat mostró Loki con HTTP 503; después Prometheus lo reportó en UP y Grafana mostró registros.
- Defectos encontrados: ver carpeta `defectos/`.
