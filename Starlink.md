# Starlink

A diferencia del resto de plugins (reimplementaciones propias de este proyecto), Starlink integra **tal cual** el build web oficial y abierto de [Dishylink](https://github.com/DaveyHert/dishylink) (© daveyhert, licencia MIT) — una app de monitorización de Starlink ya hecha y muy cuidada. La integración adapta lo mínimo imprescindible para que corra dentro de Home Assistant (rutas relativas bajo Ingress, proxys locales al dish/router) — el detalle exacto de cada cambio de código fuente está documentado en `app/starlink_dist/PATCH.md` y `app/starlink_node/PATCH.md` del propio repositorio, para quien quiera verificarlo.

## Primeros pasos

1. Instala el plugin **Starlink** y ábrelo desde el selector de plugins (icono de antena).
2. El **dish** (la antena) no necesita ninguna configuración — su IP (`192.168.100.1`) es fija y universal para cualquier instalación Starlink, el propio dish se la asigna a sí mismo.
3. El **router** normalmente tampoco necesita nada — usa la IP por defecto (`192.168.1.1`). Si tu router de Starlink no responde, es casi seguro que esa IP coincide con la de tu PROPIO router de casa (misma red `192.168.1.0/24`) — ve a la pestaña **Router** y fija la IP real a mano (verás un mensaje claro de "Router unreachable" mientras tanto).
4. Ya deberías ver datos reales en el dashboard: rendimiento, latencia, obstrucción del cielo, alineación.
5. **(Opcional) Conecta tu cuenta Starlink** para ver plan/dirección de servicio y poder tocar la configuración del router — pestaña "Account". Como esta integración no puede abrir el popup de login nativo de la app oficial (solo Electron/extensión pueden), verás el flujo alternativo: inicia sesión en starlink.com/account en OTRA pestaña de tu navegador, abre las herramientas de desarrollador (F12) → pestaña Red/Network, busca cualquier petición al propio starlink.com y copia el valor completo de la cabecera `Cookie` de esa petición, y pégalo en el campo de Starlink. Es el mismo mecanismo alternativo que ofrece la propia app oficial fuera de su versión de escritorio.

## Qué incluye

- **Dashboard del dish**: rendimiento en tiempo real, latencia, calidad de señal, mapa 3D real de obstrucción del cielo (no una aproximación), alineación de la antena, consumo eléctrico en vivo.
- **Historian real**: gráficas de energía y uso por día/semana/mes, alertas y eventos — corre como un proceso Node de fondo dedicado, con persistencia propia que sobrevive a reinicios del add-on (no se pierde el histórico al actualizar).
- **Mapa de satélites en vivo**: posición real, en 3D, de la constelación Starlink sobre tu ubicación — usa las efemérides públicas de CelesTrak.
- **Cuenta Starlink** (opcional, ver paso 5): plan contratado, dirección de servicio, y la puerta de entrada para la configuración avanzada del router.

## Configuración avanzada del router (con cuenta conectada)

Una vez tengas la cuenta conectada, la pestaña Router añade una sección "Avanzado" con:

- **Nombre de red (SSID)** y **contraseña WiFi** — aplica a todas las bandas combinadas; hay un campo aparte opcional solo para la banda de 5 GHz.
- **Bypass mode** — pone el router en modo pasarela pura, dejando que TU propio router/firewall haga de DHCP/NAT.
- **DNS personalizado** (con lista de servidores) y **DNS seguro** (DNS sobre HTTPS), de forma independiente entre sí.
- **Rango DHCP** — el primer y último "octeto" del rango de direcciones que reparte el router, dentro del bloque fijo que usa Starlink.
- **País regulatorio**, apagado individual de banda 2.4/5 GHz, band steering, modo exterior.

**Cada cambio pide confirmación explícita antes de aplicarse** — un valor equivocado (sobre todo en SSID/contraseña) puede tumbar tu propia WiFi hasta un reset físico del router, así que revisa dos veces antes de confirmar. Estas escrituras siempre pasan por tu cuenta conectada (el firmware actual de Starlink bloquea estas escrituras directas por LAN) — sin cuenta conectada, verás un aviso claro pidiéndote que la conectes primero, nunca un fallo silencioso.

**Content filtering NO está disponible**: a diferencia del resto de campos de esta lista (confirmados leyendo el esquema real del propio dispositivo), el filtrado de contenido no existe como campo en absoluto en el dispositivo — no es una limitación de esta integración, es que Starlink no lo expone por esta vía en ningún sitio.

## Notas técnicas

- El dish y el router solo responden a peticiones que llegan con su propio origen esperado (comprobación de CORS/Referer) — este plugin replica exactamente el mismo proxy same-origin que usa el propio servidor de desarrollo de Dishylink, en vez de intentar hablarles directo desde el navegador (que fallaría).
- El historian y el servidor de cuenta corren como procesos Node reales de fondo — el mismo código fuente de Dishylink, sin recortar ni reimplementar ninguna función.

## Licencia

El código de este plugin bajo `app/starlink_dist/` y `app/starlink_node/` es, salvo los cambios mínimos documentados en sus respectivos `PATCH.md`, el proyecto [Dishylink](https://github.com/DaveyHert/dishylink) de daveyhert, publicado bajo **licencia MIT** — NO bajo la licencia de "todos los derechos reservados" del resto de este repositorio. El texto completo de la licencia MIT se incluye junto al código en ambos directorios (`DISHYLINK_LICENSE.txt`). Quien obtenga ese código concreto (de Dishylink directamente, o de aquí) conserva los permisos que la MIT concede, siempre que mantenga el aviso de copyright y la propia licencia.
