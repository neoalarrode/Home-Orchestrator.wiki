# TP-Link

Mismo papel que [Tuya](Tuya) (puente de ingesta puro, sin lógica de decisión propia) pero para dispositivos **TP-Link Kasa/Tapo** — enchufes y bombillas de esa marca. Usa `python-kasa`, la MISMA librería que emplea el propio componente `tplink` oficial de Home Assistant — no es una reimplementación del protocolo hecha desde cero, así que no hace falta declarar un perfil por dispositivo como en Tuya: la librería ya sabe en tiempo real qué puede hacer cada aparato.

## Para qué sirve

- **Consumo interno**: Lighting puede pedir un "handle" a la bombilla y controlarla directamente en el mismo proceso.
- **Exposición a HA por MQTT** (opcional, por dispositivo): aparece como una entidad nativa más en Home Assistant.

## Primeros pasos

1. Instala el plugin **TP-Link** y ábrelo desde el selector de plugins.
2. **(Solo si tu dispositivo lo pide)** En la pestaña **Cuenta**, vincula tu email y contraseña de la cuenta TP-Link — algunos modelos Tapo requieren autenticación local incluso en tu propia LAN. La mayoría de enchufes/bombillas Kasa NO la necesitan.
3. Pulsa **"Buscar dispositivos"** — a diferencia de Tuya (escucha continua en segundo plano), aquí es un escaneo **activo bajo demanda**: la app manda un broadcast y recoge respuestas durante unos segundos cada vez que pulsas el botón.
4. Para cada dispositivo encontrado, dale un nombre y pulsa "Añadir" — la IP y el resto de detalles (modelo, tipo, qué módulos tiene) se rellenan solos.
5. Si un dispositivo no aparece en el escaneo automático (por ejemplo, si está en otra subred), puedes darlo de alta a mano indicando directamente su IP.

## Qué diferencia hay con Tuya

- No necesitas Device ID ni local key — solo la IP del dispositivo en tu LAN.
- El descubrimiento es bajo demanda (pulsas un botón), no una escucha continua de fondo.
- Los dispositivos que pidan cuenta y no la tengas vinculada aparecen marcados como "pide cuenta" en el listado de descubrimiento, para que sepas por qué no se añaden solos.

## Notas

- Si expones un dispositivo a HA por MQTT y luego lo controlas también desde Lighting, ambos caminos conviven sin problema — es exactamente el mismo patrón que Tuya.
