---
title: "The Heat Was Off for 3 Hours and Nobody Got an Alert. So I Built One with AI"
date: "2026-12-19T01:00:00-05:00"
slug: thermostat-off-3-hours-now-my-phone-warns-me
description: "Someone bumped our thermostat, the heat was off from 7 PM to 10 PM and nobody got an alert. So I asked AI to help me build one with Uptime Kuma and ntfy."
tags:
- diy
- artificial-intelligence
- automation
featured: true
draft: false
---

Yesterday someone bumped our thermostat with the shoulder and it turned off. That was at 7 PM. We only noticed at 10 PM.

Outside it was around 27°F (-3°C), feeling like 20°F (-7°C). Michigan in December, you know 🥶

*(Outside temperature: average for my area between 7 and 10 PM, from [Open-Meteo](https://open-meteo.com).)*

Three hours without heat and not one notification. No push, no email, nothing.

## Ecobee doesn't tell you?

That was my first question too. I searched and couldn't find any built-in alert for when the thermostat loses power or drops off the Wi-Fi. In [this thread](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603) a user says ecobee support told them there is no way to do it, and on the [beestat forum](https://community.beestat.io/t/wifi-connection/234) another owner was looking for the same thing and didn't find it.

When you think about it, it makes sense. If the thermostat is off, it can't send you "hey, I'm off" 😂 Someone else has to watch it.

## So I asked the AI

It was almost midnight. I opened the terminal on my home server and asked Claude Code to help me build my own alert, using the same rules I already use for everything on that server.

[Uptime Kuma](https://github.com/louislam/uptime-kuma) pings the thermostat every minute. If the ping fails 3 times in a row, it sends the alert (3 times, so one lost packet doesn't wake me up at 2 AM). [ntfy](https://ntfy.sh) delivers it to my iPhone and Gmail sends a copy. While I was there I added two other services from my network that I really don't want to lose.

By the way, the thermostat doesn't have any web port open, so ping was the only option.

## Why two ntfy servers

This part took me more time to think than to build.

I run my own ntfy server at home, so my alerts stay with me. The problem is that this server only answers inside my network. On 5G my phone gets there through a VPN (Cloudflare WARP), and if the VPN is off, the alert never arrives.

So every alert goes out three ways. My own ntfy gets the full message, with the device name. The public ntfy.sh gets only a generic "something changed, connect the VPN and check ntfy", with no device name and no IP. Gmail gets a copy. Wherever I am, the phone buzzes, I turn on the VPN and I see what happened.

One detail about the iPhone: Apple only lets an app receive notifications through Apple's own push service, and my server has no access to it. ntfy.sh does. So when an alert comes in, my server sends ntfy.sh just a "there's a new message" signal, without the text. ntfy.sh passes that signal through Apple, the app wakes up and downloads the message straight from my server. The alert text never goes through ntfy.sh.

## The safety part

I care a lot about this on a home server. These rules were already in my notes, so the AI followed them:

- Both apps listen only on `127.0.0.1`. The only way in is nginx, with HTTPS (Let's Encrypt).
- ntfy is private by default (`deny-all`). Nobody reads or posts without a login.
- Uptime Kuma has its own ntfy user, with a token that can only post to one topic. It can't read anything.
- Passwords and the token stay in a file only root can read. Not in the compose file, not in git.
- If you copy this, use a long random topic name on ntfy.sh. Anyone who guesses the name can read it.
- Backup of the nginx config before touching anything. Always.

## The setup

Here is the compose file, with my real names changed to `example.com`:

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

The ntfy users and the token are a few commands:

```bash
docker exec -it ntfy ntfy user add me                       # my phone
docker exec -it ntfy ntfy user add kuma                     # Uptime Kuma
docker exec ntfy ntfy access me alerts read-write
docker exec ntfy ntfy access kuma alerts write-only
docker exec ntfy ntfy token add --label uptime-kuma kuma    # paste this token into Uptime Kuma
```

In nginx, ntfy needs buffering off because the app keeps a long connection open:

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

For the generic message I used the Webhook notification in Uptime Kuma. The Ntfy one always puts the device name in the text, and I didn't want that on a public server:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## How long it took

My first message to the AI was at 11:43 PM. At 11:54 PM both containers were running, with HTTPS, tested. Around 1 AM everything was working on my phone, with a step by step manual and one bug fixed. Less than one hour and a half.

I liked that it read my server notes first and did everything the same way as my other services: same folders, same nginx style, same certificate. It tested every URL from inside the container, and it showed me the plan before touching anything.

It also made mistakes, of course. It told me my ntfy subscription was ready, and it wasn't. Subscriptions live in each app or browser, so the server can't create them for you. I did it myself. Later I got an `HTTP 400 topic invalid` while testing. The AI sent the same request from inside the container, the server was fine, and the problem was something extra I had in the topic field. My fault 😂

## What it doesn't catch

A ping finds a thermostat without power or out of the network. If someone puts it on "Off" in the menu and it stays powered, the ping won't see it. For that you need ecobee's API.

And if my server goes down, nothing warns me, because the monitor lives there too. An external heartbeat is next on my list.

My advice is the same I always give: learn AI, and start with the problems in your own house. If you try to build something like this and get stuck, reach out. I'm here 🙃
