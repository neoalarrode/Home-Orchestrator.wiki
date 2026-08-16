# Lighting

Iluminación adaptativa por zona: color y brillo siguen la posición real del sol a lo largo del día (nunca una hora de reloj fija), con encendido/apagado por presencia y reglas condicionales configurables. Mismo patrón que Climate: cada zona corre su propio `ZoneRunner`, una sola conexión WebSocket/MQTT compartida por todas.

## Dos vías de control

Una regla puede referenciar luces de dos formas, no excluyentes:

- **Un `light.*` ya expuesto en HA** — nativo, o publicado por otro plugin vía MQTT Discovery (Tuya incluido). Se controla con los servicios estándar `light.turn_on`/`light.turn_off` por WebSocket, sin que Lighting necesite saber de qué marca es.
- **Un actuador de otro plugin cargado** (hoy Tuya), referenciado como `tuya:<device_id>[:<índice>]` — controlado directamente en el mismo proceso, sin pasar por HA/MQTT. El mismo dispositivo puede seguir viéndose como `light.*` en HA (voz, Lovelace, otras automatizaciones) mientras Lighting lo controla por la vía directa.

## Configuración de una zona

- **Nombre**.
- **Presencia**: sensores de presencia (varios, separados por comas), qué estados cuentan como "ocupado", encender solo al detectar presencia, apagar al quedarse vacía (con margen en segundos antes de apagar).
- **Curva de color/brillo**: brillo mínimo/máximo (%) y color mínimo/máximo (K, cálido↔frío) — la app interpola entre esos límites según la posición real del sol, no una hora fija. Hay presets de partida por tipo de estancia que rellenan los 4 campos.
- **Reaplicar** color/brillo cada N minutos (para que una luz que se enciende a mitad de la curva reciba el valor correcto, no el de cuando se encendió).
- **Respetar cambios manuales**: si alguien cambia brillo/color a mano, no se pisa hasta que la luz se apague y se vuelva a encender.
- **Transición** (segundos) al cambiar brillo/color.
- **Reglas condicionales**: lista de reglas con nombre, una condición opcional (`entity_id` + valores que la activan — por ejemplo `media_player.salon_tv` = `playing, paused`) y las luces que aplican en cada caso, cada una con su modo: color + brillo completo, solo brillo, o solo encendido/apagado. Ejemplo típico: "TV encendida" con luces laterales en vez del techo, y una regla "Normal" de respaldo sin condición.

## Notas

- El brillo/color en vivo de cada luz se puede ajustar manualmente desde el propio dashboard, sin salir a la app del fabricante.
- Las reglas se evalúan en orden — la primera cuya condición se cumpla gana; una regla sin condición sirve de "por defecto" al final de la lista.
