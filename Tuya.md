# Tuya

Puente de ingesta puro para dispositivos Tuya-por-LAN — sin lógica de decisión propia (esa vive en quien consuma los dispositivos: hoy Climate y Lighting). Habla el protocolo Tuya-por-LAN directamente (cifrado AES-ECB con la `local_key` propia de cada dispositivo — requisito real del protocolo, no una elección de este proyecto), sin depender de la nube de Tuya para el control del día a día.

## Dos usos, no excluyentes

- **Consumo interno**: otro plugin (Climate, Lighting) pide un handle al dispositivo y lo controla en el mismo proceso, sin pasar por Home Assistant.
- **Exposición a HA por MQTT Discovery**: opcional, por dispositivo — aparece como una entidad nativa más en HA.

## Dar de alta un dispositivo

Necesitas tres datos por dispositivo: **Device ID**, **dirección IP en la LAN** y **local key** (el secreto de emparejamiento — Tuya no lo expone en la app oficial sin más). Dos caminos:

1. **Manual**: si ya tienes esos tres datos (por ejemplo de una extracción previa), rellenas el formulario tú mismo, más un **perfil de dispositivo** en YAML declarativo (qué DP de Tuya es el switch, la temperatura actual, el objetivo...).
2. **Descubrimiento + cuenta vinculada** (recomendado): vinculas una cuenta de desarrollador de Tuya IoT Platform (Región, Access ID, Access Secret — nunca la cuenta de la app normal). La app escucha pasivamente los broadcasts UDP de tu LAN (puertos 6666/6667/7000) y lista lo que ve. Para cada dispositivo detectado, pulsas "Resolver" — la app consulta la nube de Tuya con tu cuenta vinculada para traer la `local_key` y el esquema DP reales, y genera un perfil de partida que revisas/editas en el formulario de siempre antes de guardar. Nada se conecta ni persiste hasta que confirmas.

## Notas de seguridad

- El descubrimiento es pasivo — nunca añade nada por su cuenta, solo enseña lo que ha visto en la LAN.
- La cuenta de Tuya IoT Platform vinculada solo se usa para resolver `local_key`/esquema; el control del día a día es 100% LAN, sin ida y vuelta a la nube.
- AES-ECB con clave fija/por dispositivo es un requisito real del protocolo Tuya-por-LAN (mismo enfoque que `tinytuya`, la referencia de facto de la comunidad) — no un algoritmo elegido por este proyecto.
