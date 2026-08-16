# TP-Link

Mismo papel que Tuya (puente de ingesta puro, sin lógica de decisión propia), pero para dispositivos TP-Link Kasa/Tapo, usando `python-kasa` — la MISMA librería que usa el componente `tplink` real de Home Assistant, no una reimplementación propia del protocolo. Por eso no hace falta un perfil declarativo por dispositivo como en Tuya: `python-kasa` ya dice en tiempo real qué módulos tiene cada uno (`device.modules`).

## Dos usos, no excluyentes

- **Consumo interno**: Lighting puede pedir un handle a la bombilla y controlarla en el mismo proceso.
- **Exposición a HA por MQTT Discovery**: opcional, por dispositivo.

## Dar de alta un dispositivo

1. (Opcional) Vincula tu cuenta TP-Link (email + contraseña) en "Cuenta" — solo hace falta para dispositivos que requieren autenticación en la propia LAN (algunos modelos Tapo).
2. **Descubrimiento activo bajo demanda**: a diferencia de Tuya (escucha pasiva continua), aquí pulsas "Buscar dispositivos" y la app manda un broadcast y recoge respuestas durante unos segundos — no hace falta un listener de fondo persistente.
3. Para cada dispositivo encontrado (o manualmente, con su IP), das de alta con un nombre — `python-kasa` resuelve solo el resto (modelo, tipo, módulos disponibles).

## Notas

- No necesitas Device ID ni local key como en Tuya — solo la IP en la LAN.
- Si un dispositivo pide autenticación y no has vinculado la cuenta TP-Link, aparecerá marcado como "pide cuenta" en el descubrimiento.
