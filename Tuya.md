# Tuya

Puente de ingesta puro para dispositivos que hablan el protocolo **Tuya-por-LAN** (la mayoría de enchufes/luces/climatizadores "genéricos" que se controlan desde apps como Smart Life o Tuya Smart) — sin lógica de decisión propia: quien decide qué hacer con el dispositivo es Climate o Lighting, o tú mismo desde Home Assistant si lo expones por MQTT. Habla directamente con el dispositivo en tu LAN, sin pasar por la nube de Tuya para el control del día a día — la nube solo se usa, opcionalmente, para RESOLVER las credenciales de emparejamiento la primera vez.

## Para qué sirve

- **Consumo interno**: Climate o Lighting piden un "handle" al dispositivo y lo controlan directamente, en el mismo proceso — sin ida y vuelta por Home Assistant.
- **Exposición a HA por MQTT** (opcional, marcable por dispositivo): aparece como una entidad nativa más en Home Assistant, para usarlo en tus propias automatizaciones o Lovelace.

## Antes de empezar: qué necesitas

Para dar de alta un dispositivo Tuya hacen falta tres datos técnicos que la app de Tuya **no te enseña directamente**: el **Device ID**, la **IP en tu LAN** y la **local key** (el secreto de emparejamiento). Hay dos caminos para conseguirlos:

### Camino recomendado: vincular tu cuenta de Tuya IoT Platform

Esto es gratis y no tiene nada que ver con tu email/contraseña normal de la app Tuya/Smart Life — es una cuenta de *desarrollador*, separada.

1. Crea una cuenta en [iot.tuya.com](https://iot.tuya.com) (Tuya IoT Platform) y crea un proyecto ("Cloud Development", tipo "Smart Home").
2. Vincula tu cuenta normal de la app (la que usas en el móvil) a ese proyecto — Tuya te guía en su propio panel para esto ("Link Tuya App Account").
3. Del proyecto, apunta el **Access ID/Client ID** y el **Access Secret/Client Secret**, y tu **Región** (eu, us, cn...).
4. En Home Orchestrator, pestaña **Cuenta** del plugin Tuya, rellena Región + Access ID + Access Secret y guarda.
5. Pulsa **"Buscar dispositivos"** — la app escucha pasivamente lo que tus dispositivos Tuya emiten por broadcast en tu LAN (no hace falta que hagas nada en cada dispositivo) y los lista.
6. Para cada dispositivo detectado, pulsa **"Resolver"** — la app consulta tu cuenta vinculada para traer la `local_key` real y el esquema de datos del dispositivo, y te prepara un perfil de partida.
7. Revisa el formulario (ya rellenado) y pulsa **"Añadir"** — nada se conecta hasta este paso.

### Camino manual (si ya tienes los tres datos)

Si ya extrajiste Device ID/IP/local key por otra vía, puedes rellenar el formulario "+ Añadir dispositivo" a mano, más un **perfil YAML** describiendo qué "DP" (data point) de Tuya es cada cosa:

```yaml
name: Mi termostato
climates:
  - name: Clima
    switch_dp: 1
    current_temp_dp: 3
    target_temp_dp: 2
```

Esto es solo para casos avanzados — para la mayoría, el camino de descubrimiento + cuenta vinculada es mucho más simple y no requiere saber nada de DPs.

## Notas de seguridad y del protocolo

- El descubrimiento es **pasivo** — solo escucha lo que tus dispositivos ya emiten por tu propia red, nunca se conecta a nada por su cuenta ni añade nada sin que tú pulses "Añadir".
- La cuenta de Tuya IoT Platform vinculada se usa solo para RESOLVER credenciales — una vez el dispositivo está dado de alta, el control del día a día es 100% por tu LAN, sin ida y vuelta a la nube de Tuya.
- El cifrado del protocolo (AES en modo ECB, con la `local_key` propia de cada dispositivo) es un requisito real del propio protocolo Tuya-por-LAN — no una decisión de diseño de este proyecto. Es el mismo enfoque que usa `tinytuya`, la librería de referencia de la comunidad para este mismo protocolo.
