# Puente BLE (Battery-Orchestrator-BLE-Bridge)

Complemento **separado** — un repositorio y un add-on distintos de Home Orchestrator ([neoalarrode/Battery-Orchestrator-BLE-Bridge](https://github.com/neoalarrode/Battery-Orchestrator-BLE-Bridge)) — necesario solo si quieres controlar una batería EcoFlow por **Bluetooth** en vez de (o además de) por la nube.

## Por qué existe, por qué es un add-on aparte

Home Orchestrator corre en su propio contenedor Docker, sin acceso al adaptador Bluetooth del host. El puente BLE es un `custom_component` genérico que vive **dentro del proceso de Home Assistant Core** — el único sitio con acceso real al Bluetooth (adaptador local o vía un [ESPHome Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy.html), si tu batería no está al alcance directo del propio HA). Home Orchestrator nunca habla BLE por su cuenta: le pide cosas al puente por **servicios de Home Assistant** (`battery_orchestrator_ble_bridge.discover`, `.get_state`, `.set_charging_task`, `.set_discharging_task`, `.disconnect`), el mismo patrón que ya usa para descubrir zonas de Climate.

Es genérico de marca (el campo `brand` de cada servicio) — hoy solo implementa EcoFlow, pero está pensado para poder sumar otras marcas sin rediseñar nada.

## Cuándo lo necesitas

Solo si tu batería EcoFlow va a controlarse en modo:

- **Bluetooth** — control 100% local, sin depender de la nube de EcoFlow en absoluto. Necesita que la batería esté al alcance de Bluetooth de tu HA (o de un ESPHome BT Proxy).
- **Híbrido** — intenta Bluetooth primero (más preciso, por unidad individual); si no responde, cae automáticamente al agregado de la nube en su lugar. El mejor equilibrio para la mayoría: funciona aunque el Bluetooth falle un rato, pero prioriza el dato local cuando está disponible.

Si usas el modo **Cloud** puro (ver la página de [Energy](Energy)), no necesitas este puente para nada.

## Instalación y vínculo

1. Instala el add-on **Battery-Orchestrator-BLE-Bridge** desde su propio repositorio en Home Assistant (Ajustes → Add-ons → Tienda → Repositorios, añade su URL) — v0.2.2 o superior.
2. En Home Orchestrator, al dar de alta o editar una batería EcoFlow, elige el modo **Bluetooth** o **Híbrido**.
3. Rellena el **userId numérico** de tu cuenta EcoFlow (no es la contraseña — es un identificador; se guarda una sola vez para toda la cuenta).
4. La app descubre sola la dirección Bluetooth del dispositivo a través del puente — no hace falta introducirla a mano.

## Paneles MPPT conectados directo a la batería

Si tu batería está en modo Bluetooth o Híbrido con el puente instalado, sus puertos MPPT (entrada solar directa a la batería, sin pasar por la app) se pueden dar de alta como paneles solares desde **Configuración → Solar → "+ Añadir panel / array solar" → Origen: "Puerto MPPT de una batería EcoFlow"**. Ver el detalle completo en la página de [Energy](Energy#baterías-ecoflow).

## Notas

- Varias unidades EcoFlow enlazadas (sistema BKW): los comandos se mandan siempre al dispositivo "principal" del grupo — el puente lo resuelve solo.
- El emparejamiento/handshake BLE puede tardar varios segundos de verdad, más aún a través de un ESPHome BT Proxy — Home Orchestrator usa un timeout ampliado para esto, no es un fallo si tarda un poco.
- Si una conexión falla (fuera de alcance, timeout...), no se reintenta sin más cada pocos segundos — hay un margen de enfriamiento antes de un nuevo intento, para no machacar la batería con conexiones fallidas seguidas.
