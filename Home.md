# Home Orchestrator — Documentación

Plataforma de automatización doméstica para Home Assistant: un add-on núcleo (**Energy**) más una familia de plugins independientes, instalables por separado desde la propia interfaz. Mismo criterio en todos: lógica determinista y legible de arriba a abajo, nunca un solver opaco ni dependencia de la nube del fabricante salvo que sea imprescindible.

Para instalación y visión general, ver el [README](https://github.com/neoalarrode/Home-Orchestrator#readme). Esta wiki cubre cada plugin en detalle.

## Plugins

| Plugin | Qué hace | Documentación |
|---|---|---|
| ⚡ **Energy** | Carga/descarga adaptativa de baterías domésticas, cargas diferibles | [Energy](Energy) |
| 🌡️ **Climate** | Termostatos adaptativos por zona, nativos de HA (`climate.*`) | [Climate](Climate) |
| 💡 **Lighting** | Iluminación adaptativa por zona, siguiendo el sol y la presencia | [Lighting](Lighting) |
| 🔗 **Tuya** | Puente de ingesta para dispositivos Tuya-por-LAN | [Tuya](Tuya) |
| 🔗 **TP-Link** | Puente de ingesta para dispositivos Kasa/Tapo | [TP-Link](TP-Link) |
| 🛰️ **Starlink** | Monitorización y configuración avanzada de tu Starlink | [Starlink](Starlink) |

## Complementos

| Complemento | Qué hace | Documentación |
|---|---|---|
| 🔵 **Puente BLE** | Add-on aparte, necesario solo para controlar baterías EcoFlow por Bluetooth (en vez de por la nube) desde Energy | [Puente BLE](BLE-Bridge) |

## Licencias

El código propio de este repositorio se publica bajo "todos los derechos reservados" (ver [LICENSE](https://github.com/neoalarrode/Home-Orchestrator/blob/main/LICENSE)) — visible para poder instalarlo como add-on, sin permiso de reutilización fuera de este repositorio. **Excepción**: el plugin Starlink vendoriza sin modificar su lógica el proyecto [Dishylink](https://github.com/DaveyHert/dishylink) (© daveyhert, licencia MIT) — esa parte concreta sigue bajo su licencia MIT original, no bajo la del resto del repositorio. Ver la sección "Licencia" de la página de [Starlink](Starlink) para el detalle completo.
