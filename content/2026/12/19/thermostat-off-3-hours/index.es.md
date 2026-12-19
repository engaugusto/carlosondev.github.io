---
title: "Mi Termostato Estuvo Apagado 3 Horas en el Invierno de Michigan. Ahora Mi Móvil Me Avisa"
date: "2026-12-19T01:00:00-05:00"
slug: termostato-apagado-3-horas-ahora-el-movil-avisa
description: "Alguien golpeó el termostato, la calefacción estuvo apagada de 19:00 a 22:00 y nadie recibió una alerta. Con IA, monté un monitor self-hosted con Uptime Kuma y ntfy en una noche."
tags:
- bricolaje
- inteligencia-artificial
- automatizacion
featured: true
draft: false
---

Ayer alguien le dio un golpe con el hombro al termostato y se apagó.

La calefacción estuvo apagada desde las 19:00 hasta las 22:00. Fuera hacía unos -3°C (27°F), con una sensación térmica de -7°C (20°F). Una noche normal de diciembre en Michigan. 🥶

Tres horas, y nadie recibió ni una notificación. Ni push, ni correo, nada.

*Temperatura exterior: media de mi zona entre las 19:00 y las 22:00, según [Open-Meteo](https://open-meteo.com).*

Así que esa misma noche abrí el terminal de mi servidor de casa, le pedí ayuda a Claude Code y monté mi propia alerta.

## ¿El ecobee no avisa?

Fue mi primera pregunta. Busqué y no encontré ninguna alerta integrada para cuando el termostato se queda sin corriente o se cae del Wi-Fi. Otros dueños dicen lo mismo en los foros. En [un hilo](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603), un usuario cuenta que el soporte de ecobee le dijo que no hay forma de alertar sobre eso. En el [foro de beestat](https://community.beestat.io/t/wifi-connection/234), otro dueño buscó una alerta de Wi-Fi desconectado y tampoco la encontró.

Tiene sentido si lo piensas. Si el termostato está apagado, no puede avisar a nadie de que está apagado. Tiene que darse cuenta alguien de fuera.

## La idea

Ya tengo un pequeño servidor en casa con Docker, y un nginx como reverse proxy con HTTPS delante de los servicios. El plan era sencillo: poner en ese servidor un monitor que compruebe el termostato cada minuto y, si deja de responder, me avise.

[Uptime Kuma](https://github.com/louislam/uptime-kuma) hace la comprobación. [ntfy](https://ntfy.sh) entrega el push en la app de ntfy de mi iPhone, y Gmail manda una copia por correo.

El termostato no tiene ningún puerto web abierto, así que la comprobación es un simple ping. Se ejecuta cada 60 segundos y solo alerta tras 3 fallos seguidos, para que un paquete perdido no me despierte a las 2 de la mañana. Ya puesto, añadí otros dos servicios de mi red que no quiero perder por nada.

## Por qué dos servidores ntfy

Esta fue la parte que más hubo que pensar.

Alojo mi propio servidor ntfy, así que las alertas se quedan en casa. Pero ese servidor solo responde dentro de mi red. Cuando estoy fuera, con 5G, el móvil llega a él a través de la VPN (Cloudflare WARP). Si la VPN está apagada, la alerta detallada no me llega.

Así que cada alerta sale por tres caminos:

1. Mi servidor ntfy recibe la alerta completa, con el nombre del dispositivo.
2. El servidor público ntfy.sh recibe un aviso genérico: "Algo ha cambiado. Conecta la VPN y mira ntfy." Sin nombre de dispositivo, sin IP, nada útil para un desconocido.
3. Gmail recibe una copia.

Esté donde esté, el móvil vibra. Enciendo la VPN, abro la app y veo los detalles.

Un detalle sobre el iPhone: Apple solo deja que una app reciba notificaciones a través de su propio servicio de push, y mi servidor no tiene acceso a él. ntfy.sh sí. Así que, cuando llega una alerta, mi servidor le manda a ntfy.sh solo una señal de "hay un mensaje nuevo", sin el texto. ntfy.sh pasa esa señal por Apple, la app se despierta y descarga el mensaje directamente de mi servidor. El texto de la alerta nunca pasa por ntfy.sh.

## Seguridad

Estas son las reglas que sigo en el servidor de casa, y la IA las siguió porque ya estaban en mis notas:

- Las dos apps escuchan solo en `127.0.0.1`. La única entrada es por nginx, con HTTPS (Let's Encrypt).
- ntfy es privado por defecto (`deny-all`). Nadie lee ni publica sin iniciar sesión.
- Uptime Kuma tiene su propio usuario en ntfy, con un token que solo puede publicar, y solo en un tema. No puede leer nada.
- Las contraseñas y el token están en un fichero que solo puede leer root. Ni en el compose, ni en git.
- El mensaje público no dice nada. Si copias esto, usa un nombre de tema largo y aleatorio en ntfy.sh, porque quien adivine el nombre puede leerlo.
- Copia de seguridad de la configuración de nginx antes de tocar nada.

## La configuración

Este es el compose, con mis nombres reales cambiados por `example.com`:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    volumes:
      - ./uptime-kuma:/app/data
    ports:
      - "127.0.0.1:3001:3001"     # only nginx can reach it

  ntfy:
    image: binwiederhier/ntfy
    command: serve
    restart: unless-stopped
    environment:
      NTFY_BASE_URL: https://ntfy.example.com
      NTFY_UPSTREAM_BASE_URL: https://ntfy.sh   # instant push on iOS
      NTFY_BEHIND_PROXY: "true"
      NTFY_AUTH_FILE: /var/lib/ntfy/auth.db
      NTFY_AUTH_DEFAULT_ACCESS: deny-all        # login required
      NTFY_CACHE_FILE: /var/cache/ntfy/cache.db
    volumes:
      - ./ntfy/cache:/var/cache/ntfy
      - ./ntfy/lib:/var/lib/ntfy
    ports:
      - "127.0.0.1:8092:80"
```

Los usuarios y el token de ntfy son unos pocos comandos:

```bash
docker exec -it ntfy ntfy user add me                       # my phone
docker exec -it ntfy ntfy user add kuma                     # Uptime Kuma
docker exec ntfy ntfy access me alerts read-write
docker exec ntfy ntfy access kuma alerts write-only
docker exec ntfy ntfy token add --label uptime-kuma kuma    # paste this token into Uptime Kuma
```

En nginx, ntfy necesita el buffering desactivado, porque la app mantiene una conexión larga abierta:

```nginx
server {
  listen 443 ssl;
  server_name ntfy.example.com;

  location / {
    proxy_pass http://127.0.0.1:8092;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_buffering off;
    proxy_read_timeout 3m;
  }
}
```

Para el aviso genérico usé la notificación Webhook de Uptime Kuma, y no la de Ntfy, porque la de Ntfy siempre incluye el nombre del dispositivo. El webhook publica un mensaje fijo:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## Cuánto tardé

Mi primer mensaje a la IA fue a las 23:43. A las 23:54 los dos contenedores estaban funcionando, con HTTPS, y probados. Sobre la 1 de la madrugada todo funcionaba en el móvil, incluido un manual paso a paso y un bug resuelto. Todo en menos de hora y media.

Lo que la IA hizo bien: leyó primero mis notas del servidor y siguió el mismo patrón que mis otros servicios (mismas carpetas, mismo estilo de nginx, mismo certificado). Creó los usuarios y el token, probó cada URL desde dentro del contenedor y escribió el manual. Y me enseñó el plan antes de tocar nada. Lo aprobé yo primero.

En qué se equivocó: me dijo que mi suscripción en la web de ntfy estaba lista, y no lo estaba. En ntfy, las suscripciones viven en cada app o navegador, así que el servidor no puede crearlas por ti. Me suscribí yo. Después, probando, me salió un `HTTP 400 topic invalid`. La IA repitió la misma petición desde dentro del contenedor y demostró que el servidor estaba bien. El problema era algo de más en el campo del tema. 😅

## Límites

Un ping detecta un termostato sin corriente o fuera de la red. No detecta un termostato encendido pero puesto en "Off" en el menú. Para eso hace falta la API de ecobee.

Y si se cae el servidor entero, nada me avisa, porque el monitor vive en él. Un heartbeat externo es lo siguiente de la lista.

## Lo que me llevo

Problema pequeño, riesgo real, una noche para resolverlo. La IA escribió y probó. Las decisiones las tomé yo: qué monitorizar, qué exponer y qué va a un servidor público.

Mi consejo es el de siempre: aprende IA, y empieza por los problemas de tu propia casa. 🙃
