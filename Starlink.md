# Starlink

A diferencia del resto de plugins (reimplementaciones propias), Starlink integra **tal cual** el build web oficial y abierto de [Dishylink](https://github.com/DaveyHert/dishylink) (© daveyhert, licencia MIT) — una app de monitorización de Starlink ya hecha y muy cuidada: rendimiento, latencia, obstrucción del cielo en 3D, alineación, consumo eléctrico, mapa de satélites en vivo, histórico día/semana/mes. La integración adapta lo mínimo imprescindible para que corra dentro de Home Assistant (rutas relativas bajo Ingress) — ver el detalle exacto de cada cambio de código fuente en `app/starlink_dist/PATCH.md` y `app/starlink_node/PATCH.md` del repositorio.

## Qué incluye

- **Dashboard del dish**: rendimiento, latencia, calidad de señal, obstrucción del cielo (mapa 3D real, no una aproximación), alineación, consumo eléctrico en vivo.
- **Historian real**: gráficas de energía/uso día/semana/mes, alertas y eventos — corre como proceso Node de fondo, persistente entre reinicios del add-on.
- **Cuenta Starlink**: conecta tu cuenta (pegando la cookie de sesión desde el navegador — esta integración no puede abrir un popup de login nativo, es el mismo flujo alternativo que ofrece la propia app oficial fuera de Electron) para ver plan, dirección de servicio y controlar dispositivos del router.
- **Mapa de satélites en vivo**: posición real de la constelación Starlink sobre tu ubicación, vía las efemérides públicas de CelesTrak.
- **Configuración avanzada del router** (con avisos de riesgo explícitos antes de cada cambio): nombre de red (SSID) y contraseña WiFi, bypass mode, DNS personalizado/seguro, rango DHCP, país regulatorio, apagado individual de banda 2.4/5 GHz, band steering, modo exterior. Cada escritura pasa por tu cuenta conectada (el firmware actual bloquea estas escrituras por LAN) y pide confirmación explícita — un valor equivocado puede tumbar tu WiFi hasta un reset físico del router.
  - **Content filtering NO está disponible**: no existe ningún campo así en el esquema real del dispositivo, a diferencia del resto de campos, que sí existen y están confirmados contra el dispositivo real.

## Configuración inicial

- **IP del router**: automática (192.168.1.1) por defecto. Si esa IP coincide con la de tu propio router (misma LAN), hay un campo para fijarla a mano en la pestaña Router — se aplica sin reiniciar el add-on entero.
- El dish (192.168.100.1) no necesita configuración — es la IP fija que el propio dish se asigna en su red interna con el router, igual para cualquier instalación.

## Notas técnicas

- El dish/router solo responden peticiones de su propio origen (CORS/Referer) — este plugin replica exactamente el proxy same-origin que usa el propio servidor de desarrollo de Dishylink, en vez de hablar con ellos directo desde el navegador.
- El historian y el servidor de cuenta corren como procesos Node reales de fondo (no una reimplementación en Python) — mismo código fuente que Dishylink, sin recortar funciones.

## Licencia

El código de este plugin bajo `app/starlink_dist/` y `app/starlink_node/` es, salvo los cambios mínimos documentados en sus respectivos `PATCH.md`, el proyecto [Dishylink](https://github.com/DaveyHert/dishylink) de daveyhert, publicado bajo **licencia MIT** — NO bajo la licencia de "todos los derechos reservados" del resto de este repositorio. El texto completo de la licencia MIT se incluye junto al código en ambos directorios (`DISHYLINK_LICENSE.txt`). Quien obtenga ese código concreto (de Dishylink directamente, o de aquí) conserva los permisos que la MIT concede, siempre que mantenga el aviso de copyright y la propia licencia.
