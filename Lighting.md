# Lighting

Iluminación adaptativa por zona: en vez de encender siempre al 100% de brillo y una temperatura de color fija, cada zona sigue una **curva** que interpola brillo y color según la posición real del sol a lo largo del día — cálido y tenue al amanecer/anochecer, frío y brillante a mediodía — sin que tengas que programar horas concretas. Se combina con encendido/apagado por presencia y reglas condicionales (por ejemplo, "si la TV está encendida, usa las luces laterales en vez del techo").

## Primeros pasos

1. Instala el plugin **Lighting** y ábrelo desde el selector de plugins (icono de bombilla).
2. Pulsa **"+ Añadir zona"**, dale un nombre (p. ej. "Salón").
3. En "Presencia", declara al menos un sensor si quieres encendido/apagado automático — puedes dejarlo vacío si solo quieres que Lighting ajuste el color/brillo de luces que ya enciendes tú a mano.
4. En "Curva de color/brillo", elige un preset de partida por tipo de estancia (rellena los 4 campos: brillo mín/máx, color mín/máx) o ajústalos a mano.
5. En "Reglas condicionales", añade al menos una regla — la más simple es una sin condición ("Normal") con las luces de la zona.
6. Guarda. La zona empieza a aplicar la curva sola en el siguiente ciclo (o de forma reactiva).

## Las dos formas de controlar una luz

Una regla puede apuntar a luces de dos formas, combinables en la misma zona:

- **Un `light.*` ya existente en HA** — nativo, o publicado por Tuya/TP-Link vía MQTT. Se controla por los servicios estándar `light.turn_on`/`light.turn_off`; Lighting no necesita saber de qué marca es.
- **Un actuador de Tuya directo** (`tuya:<device_id>[:índice]`) — controlado en el mismo proceso, sin pasar por Home Assistant/MQTT. El mismo dispositivo puede seguir viéndose como `light.*` en HA (para Lovelace, voz, otras automatizaciones) mientras Lighting lo controla por la vía directa — no son excluyentes.

## Presencia

- **Sensores de presencia** — uno o varios `binary_sensor.*` (o cualquier entidad), separados por comas.
- **Estados que cuentan como "ocupado"** — por defecto suele bastar con `on`, pero puedes ampliarlo (p. ej. `on, home, playing, open` para cubrir sensores de tipo distinto en la misma zona).
- **Encender solo al detectar presencia** / **Apagar al quedarse vacía** — cada uno se activa por separado; puedes querer solo uno de los dos.
- **Margen antes de apagar (segundos)** — para no apagar la luz al primer segundo sin movimiento detectado.

## Sensor de lux (encender/apagar según luz real)

Opcional, pero soluciona un problema real de la presencia sola: sin él, la zona enciende la luz en cuanto detecta presencia, incluso en pleno día con el sol entrando a raudales. Con un **sensor de lux** (`sensor.*` que reporte iluminancia) declarado:

- Con presencia, la luz **solo se enciende si además está oscuro de verdad** — por debajo del umbral que fijes en "Luz suficiente a partir de (lux)" (300 lux por defecto, un nivel típico de "bien iluminado para estar/leer").
- Si se hace de día (o entra sol de golpe) mientras la zona sigue ocupada, la luz **se apaga sola** — no hace falta esperar a que la habitación se quede vacía.
- Nunca decide apagar una luz que enciendes tú a mano estando ya claro — solo actúa sobre lo que la propia zona encendió.
- Sin sensor declarado (el campo por defecto), el comportamiento es exactamente el de siempre: el encendido depende solo de la presencia.

## La curva de color/brillo

Cuatro números por zona: **brillo mínimo/máximo (%)** y **color mínimo/máximo (K)** — el color en Kelvin va de cálido (números bajos, ~2700K) a frío (números altos, ~6500K). Lighting interpola entre esos límites según dónde está el sol ahora mismo, no según la hora del reloj — así una tarde nublada de invierno y una tarde despejada de verano a la misma hora se comportan distinto, siguiendo la luz real. Hay presets de partida por tipo de estancia que rellenan los 4 campos de golpe, editables después.

- **Reaplicar cada N minutos** — para que una luz que se enciende a media curva (por ejemplo a las 16:00) reciba el valor correcto de ese momento, no el de cuando arrancó Lighting.
- **Respetar cambios manuales** — si alguien cambia el brillo/color a mano desde la app del fabricante o Lovelace, Lighting no lo pisa hasta que la luz se apague y se vuelva a encender.
- **Transición (segundos)** — suaviza el cambio de brillo/color en vez de saltar de golpe.

## Reglas condicionales

Cada zona tiene una lista de reglas, evaluadas en orden — la primera cuya condición se cumpla es la que se aplica ese momento:

- **Nombre** — solo para identificarla.
- **Condición** (opcional) — una entidad y los valores que la activan, por ejemplo `media_player.salon_tv` = `playing, paused`.
- **Luces afectadas**, cada una con su modo:
  - **Color + brillo** — aplica la curva completa.
  - **Solo brillo** — respeta el color que ya tenga la luz, solo ajusta brillo.
  - **Solo encendido/apagado** — no toca color ni brillo, solo enciende/apaga.

Ejemplo típico: una regla "TV encendida" (condición: `media_player.salon_tv` en `playing`) que apunta a las luces laterales en modo "solo encendido", y una regla "Normal" sin condición al final que apunta al techo con "color + brillo" — así, viendo la tele, se usan las laterales; el resto del tiempo, el techo con la curva normal.

## Control manual desde el dashboard

Además de las reglas automáticas, el propio panel de Lighting deja ajustar brillo/color en vivo de cualquier luz de la zona, sin salir a la app del fabricante — útil para probar valores antes de fijarlos en una regla.
