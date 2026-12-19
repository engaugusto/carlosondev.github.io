---
title: "La Calefacción Estuvo Apagada 3 Horas y Nadie Recibió una Alerta. Así que Monté Una con IA"
date: "2026-12-19T01:00:00-05:00"
slug: termostato-apagado-3-horas-ahora-el-movil-avisa
description: "Alguien golpeó nuestro termostato, la calefacción estuvo apagada de 19:00 a 22:00 y nadie recibió una alerta. Así que le pedí ayuda a la IA y monté una con Uptime Kuma y ntfy."
tags:
- bricolaje
- inteligencia-artificial
- automatizacion
featured: true
draft: false
---

Ayer alguien le dio con el hombro a nuestro termostato y se apagó. Eso fue a las 19:00. No nos dimos cuenta hasta las 22:00.

Fuera hacía unos -3°C (27°F), con una sensación de -7°C (20°F). Michigan en diciembre, ya sabes 🥶

*(Temperatura exterior: media de mi zona entre las 19:00 y las 22:00, según [Open-Meteo](https://open-meteo.com).)*

Tres horas sin calefacción y ni una notificación. Ni push, ni correo, nada.

## ¿El ecobee no avisa?

Esa también fue mi primera pregunta. Busqué y no encontré ninguna alerta integrada para cuando el termostato se queda sin corriente o se cae del Wi-Fi. En [este hilo](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603) un usuario cuenta que el soporte de ecobee le dijo que no hay forma, y en el [foro de beestat](https://community.beestat.io/t/wifi-connection/234) otro dueño buscaba lo mismo y no lo encontró.

Pensándolo bien, tiene sentido. Si el termostato está apagado, no puede mandarte "oye, me he apagado" 😂 Alguien de fuera tiene que vigilarlo.

## Así que se lo pedí a la IA

Era casi medianoche. Abrí el terminal de mi servidor de casa y le pedí a Claude Code que me ayudara a montar mi propia alerta, con las mismas reglas que ya uso para todo en ese servidor.

[Uptime Kuma](https://github.com/louislam/uptime-kuma) hace ping al termostato cada minuto. Si el ping falla 3 veces seguidas, manda la alerta (3 veces para que un paquete perdido no me despierte a las 2 de la mañana). [ntfy](https://ntfy.sh) la entrega en mi iPhone y Gmail manda una copia. Ya puesto, añadí otros dos servicios de mi red que no quiero perder por nada.

Por cierto, el termostato no tiene ningún puerto web abierto, así que el ping era la única opción.

## Por qué dos servidores ntfy

Esta parte me llevó más tiempo pensarla que montarla.

Tengo mi propio servidor ntfy en casa, así que mis alertas se quedan conmigo. El problema es que ese servidor solo responde dentro de mi red. Con 5G el móvil llega a él por la VPN (Cloudflare WARP), y si la VPN está apagada, la alerta no llega nunca.

Así que cada alerta sale por tres caminos. Mi ntfy recibe el mensaje completo, con el nombre del dispositivo. El ntfy.sh público recibe solo un genérico "algo ha cambiado, conecta la VPN y mira ntfy", sin nombre de dispositivo y sin IP. Gmail recibe una copia. Esté donde esté, el móvil vibra, enciendo la VPN y veo lo que ha pasado.

Un detalle sobre el iPhone: Apple solo deja que una app reciba notificaciones a través de su propio servicio de push, y mi servidor no tiene acceso a él. ntfy.sh sí. Así que, cuando llega una alerta, mi servidor le manda a ntfy.sh solo una señal de "hay un mensaje nuevo", sin el texto. ntfy.sh pasa esa señal por Apple, la app se despierta y descarga el mensaje directamente de mi servidor. El texto de la alerta nunca pasa por ntfy.sh.

## La parte de seguridad

Esto me importa mucho en un servidor de casa. Estas reglas ya estaban en mis notas, así que la IA las siguió:

- Las dos apps escuchan solo en `127.0.0.1`. La única entrada es nginx, con HTTPS (Let's Encrypt).
- ntfy es privado por defecto (`deny-all`). Nadie lee ni publica sin iniciar sesión.
- Uptime Kuma tiene su propio usuario en ntfy, con un token que solo publica en un tema. No puede leer nada.
- Las contraseñas y el token están en un fichero que solo lee root. Ni en el compose, ni en git.
- Si lo copias, usa un nombre de tema largo y aleatorio en ntfy.sh. Quien adivine el nombre puede leerlo.
- Copia de seguridad de la configuración de nginx antes de tocar nada. Siempre.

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

En nginx, ntfy necesita el buffering desactivado porque la app mantiene una conexión larga abierta:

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

Para el mensaje genérico usé la notificación Webhook de Uptime Kuma. La de Ntfy siempre pone el nombre del dispositivo en el texto, y no quería eso en un servidor público:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## Cuánto tardé

Mi primer mensaje a la IA fue a las 23:43. A las 23:54 los dos contenedores estaban funcionando, con HTTPS, probados. Sobre la 1 de la madrugada todo funcionaba en el móvil, con un manual paso a paso y un bug resuelto. Menos de hora y media.

Me gustó que leyera primero mis notas del servidor e hiciera todo igual que en mis otros servicios: mismas carpetas, mismo estilo de nginx, mismo certificado. Probó cada URL desde dentro del contenedor y me enseñó el plan antes de tocar nada.

También se equivocó, claro. Me dijo que mi suscripción en ntfy estaba lista, y no lo estaba. Las suscripciones viven en cada app o navegador, así que el servidor no puede crearlas por ti. Me suscribí yo. Después, probando, me salió un `HTTP 400 topic invalid`. La IA mandó la misma petición desde dentro del contenedor, el servidor estaba bien, y el problema era algo de más que yo había puesto en el campo del tema. Culpa mía 😂

## Lo que no detecta

Un ping detecta un termostato sin corriente o fuera de la red. Si alguien lo pone en "Off" en el menú y sigue con corriente, el ping no lo ve. Para eso hace falta la API de ecobee.

Y si se cae mi servidor, nada me avisa, porque el monitor también vive ahí. Un heartbeat externo es lo siguiente de la lista.

Mi consejo es el de siempre: aprende IA, y empieza por los problemas de tu propia casa. Si intentas montar algo así y te atascas, escríbeme. Aquí estoy 🙃
