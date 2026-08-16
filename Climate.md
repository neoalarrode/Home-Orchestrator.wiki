# Climate

Termostatos adaptativos por zona. A diferencia de una integración típica de climatización, cada zona que declares aparece en Home Assistant como una entidad **`climate.*` nativa** — la misma tarjeta de termostato de siempre, visible en HomeKit/Matter, controlable por voz, y usable en cualquier automatización tuya como cualquier otro `climate.*`. No hace falta un panel aparte para controlarla día a día, aunque el panel de Climate existe para configurarla y ver el detalle.

La decisión de cuándo calentar/enfriar la toma el propio add-on (nunca el dispositivo ni una nube), conectado a Home Assistant por una única conexión WebSocket compartida por todas las zonas — no una por zona, así que dar de alta una zona nueva no reconecta nada.

## Qué hace, en una frase

Cada zona lee su temperatura actual, decide si tiene que calentar, enfriar o no hacer nada según tu objetivo y tu histéresis, y enciende/apaga los switches (o delega en un aire acondicionado que ya tiene su propio termostato) — todo con presets automáticos por presencia si los configuras.

## Primeros pasos

1. Instala el plugin **Climate** desde Configuración → pestaña de plugins (o desde el selector de nivel superior).
2. Ábrelo desde el selector de plugins de la cabecera (icono de termómetro).
3. Pulsa **"+ Añadir zona"** y rellena, como mínimo:
   - Un **nombre** (p. ej. "Salón").
   - El **sensor de temperatura actual** de esa estancia (p. ej. `sensor.salon_temperatura`).
   - Al menos un modo de actuación — ver "Cómo se acciona la zona" más abajo.
4. Guarda. La zona empieza a decidir sola en el siguiente ciclo (o de forma reactiva, en cuanto cambie el sensor de temperatura).
5. Ajusta el objetivo de temperatura y el modo (calor/frío/apagado) desde la propia tarjeta de termostato — en Climate, en HA, o donde la tengas en Lovelace.
6. Si quieres presets automáticos por presencia, vuelve a editar la zona y rellena la sección de "Presets" (ver más abajo).

## Cómo se acciona la zona

Puedes combinar cualquiera de estas cuatro vías en una misma zona:

- **Switches de calor** — uno o varios `switch.*` que se encienden para calentar.
- **Switches de frío** — igual, para aire acondicionado sin termostato propio.
- **Delegados `climate.*`** — si ya tienes un aire acondicionado con SU PROPIO termostato (una entidad `climate.*` existente), Climate puede delegar en él en vez de encender/apagar un switch a ciegas — le manda el modo y la temperatura objetivo, y ese dispositivo se encarga del resto.
- **Humidificadores/deshumidificadores** — entidades `humidifier.*`, opcional, para el objetivo de humedad.

## Sensores opcionales

- **Humedad** — para mostrarla y, si declaras un objetivo, para los humidificadores.
- **Temperatura exterior** y **previsión (`weather.*`)** — la zona los usa como contexto, no son obligatorios.
- **Presencia** (uno o varios `binary_sensor.*`) — para presets automáticos y para "detectar ventana abierta sin sensor dedicado" (ver abajo).
- **Puerta/ventana** (`binary_sensor.*`) — si tienes sensores reales de apertura.
- **Detectar ventana abierta por caída brusca de temperatura** — actívalo si NO tienes sensor de apertura: la zona deja de calentar/enfriar sola si detecta una bajada/subida anómala de temperatura típica de una ventana recién abierta.

## Presets

Un preset es un perfil con su propio objetivo de calor/frío — se declaran en texto libre, uno por línea:

```
Noche; calor=19; frio=26
Teletrabajo; calor=21.5; frio=24.5
```

Puedes aplicarlos a mano desde la tarjeta de termostato, o dejar que la zona los aplique sola:
- **Preset cuando hay presencia** — por ejemplo "Teletrabajo".
- **Preset cuando NO hay presencia** — por ejemplo "Noche" o un preset de ahorro.

## Límites y prioridad

- **Temperatura mínima/máxima permitida** — la zona nunca pide un objetivo fuera de este rango.
- **Histéresis (°C)** — margen antes de encender/apagar, para no estar conmutando el switch constantemente por un decimal.
- **Prioridad**: **Confort** (objetivo siempre, sin restricciones), **Ahorro** (más tolerante, prioriza no gastar) o **Manual** (la zona no decide sola, solo ejecuta lo que le pidas desde la tarjeta).
- **Reparto de potencia** (opcional) — si declaras un sensor de potencia de toda la vivienda y un límite en W para esta zona concreta, Climate lo respeta al decidir si enciende.

## Modo simulación

Igual que en Energy: actívalo por zona para ver exactamente qué decidiría la zona (reflejado en su estado) sin tocar ningún switch/dispositivo real — útil para probar la configuración antes de confiar en ella.

## Notas técnicas

- Una sola conexión WebSocket y una sola conexión MQTT para **todas** las zonas de Climate, no una por zona.
- Un actuador de otro plugin (hoy Tuya) se puede usar aquí directamente, sin pasar por Home Assistant — mismo mecanismo de "proveedor de actuadores" que usa Lighting con sus propias reglas.
