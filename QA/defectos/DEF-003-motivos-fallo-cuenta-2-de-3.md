# DEF-003 · "Motivos de los intentos fallidos" cuenta 2 en vez de 3
Gravedad: Baja
Estado: Abierto, causa por confirmar
Encontrado: 8 de diciembre de 2026 · dashboard de Keycloak

## Pasos para repetirlo
1. Con Keycloak, escribir una contraseña incorrecta 3 veces para el mismo usuario.
2. Abrir el dashboard de Keycloak y ver "Motivos de los intentos fallidos".
3. Consultar en Prometheus: sum by (error) (keycloak_user_events_total{event="login"})

## Resultado esperado
Contraseña incorrecta: 3.

## Resultado obtenido
El panel de Grafana muestra 2; Prometheus muestra 3 (invalid_user_credentials).

## Nota
Puede deberse a cómo el panel calcula el aumento en el periodo. Pendiente de confirmar con el equipo.

## Evidencia
evidencias/caso-13-bloqueo-keycloak/
