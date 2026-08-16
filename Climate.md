# Climate

Termostatos adaptativos por zona. A diferencia de una integración típica, cada zona se expone como una entidad **`climate.*` nativa de Home Assistant** vía MQTT Discovery — aparece en HomeKit/Matter, en Lovelace con la tarjeta de termostato estándar, y en cualquier automatización como cualquier otro `climate.*`, sin depender de un panel propio para controlarla. La lógica de decisión corre en el propio add-on (nunca en el dispositivo ni en la nube) y se conecta a Home Assistant por WebSocket — una sola conexión para todas las zonas, tanto para eventos reactivos (cambios de sensor) como para acciones puntuales.

## Qué hace

Por cada zona, cada ciclo (y también de forma reactiva ante cambios de sensor):

- Lee la temperatura/humedad actual, la previsión exterior (si declaraste `weather.*`), presencia y sensores de puerta/ventana.
- Decide el modo (calor/frío/apagado) según el objetivo de temperatura, la histéresis configurada y la prioridad elegida (Confort, Ahorro o Manual).
- Acciona directamente los switches de calor/frío declarados, o delega en un `climate.*` existente (por ejemplo un aire acondicionado con su propio termostato) si lo prefieres controlar así en vez de por switch.
- Detecta ventana abierta por caída brusca de temperatura, sin necesitar un sensor dedicado (opcional, activable por zona).
- Aplica presets (perfiles con su propio objetivo de calor/frío) automáticamente por presencia, o los deja disponibles para cambiarlos a mano desde la tarjeta de termostato.
- Reparte potencia entre zonas si declaras un sensor de potencia de toda la vivienda y un límite por zona, para no disparar la potencia contratada.

## Configuración de una zona

Desde "+ Añadir zona":

- **Nombre**.
- **Sensores**: temperatura actual (obligatorio), humedad, temperatura exterior y entidad `weather.*` (todos opcionales).
- **Actuación**: switches de calor/frío, delegados `climate.*` (aire acondicionado con termostato propio), humidificadores/deshumidificadores — cualquier combinación.
- **Presencia/aperturas**: sensores de presencia, sensores de puerta/ventana, y la opción de detectar ventana abierta sin sensor dedicado (por caída brusca de temperatura).
- **Presets**: lista libre (`Nombre; calor=19; frio=26`), más el preset a aplicar automáticamente con/sin presencia.
- **Límites**: temperatura mínima/máxima permitida, histéresis, prioridad (Confort/Ahorro/Manual), humedad objetivo.
- **Reparto de potencia** (opcional): sensor de potencia de toda la vivienda + límite de potencia de la zona en W.
- **Modo simulación** por zona: calcula y publica el estado, pero nunca acciona los dispositivos de verdad — igual filosofía que Energy.

## Notas

- Una sola conexión WebSocket y una sola conexión MQTT para todas las zonas — no una por zona, ni una reconexión completa al añadir una nueva.
- Los actuadores de otros plugins (hoy Tuya, vía su propio "proveedor de actuadores") se pueden usar directamente aquí sin pasar por HA/MQTT — mismo mecanismo que usa Lighting.
