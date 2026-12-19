---
title: "My Thermostat Was Off for 3 Hours in a Michigan Winter. Now My Phone Warns Me"
date: "2026-12-19T01:00:00-05:00"
slug: thermostat-off-3-hours-now-my-phone-warns-me
description: "Someone bumped the thermostat, the heat was off from 7 PM to 10 PM and nobody got an alert. With AI, I built a self-hosted monitor with Uptime Kuma and ntfy in one evening."
tags:
- diy
- artificial-intelligence
- automation
featured: true
draft: false
---

Yesterday someone bumped the thermostat with a shoulder, and it turned off.

The heat was off from 7 PM until 10 PM. Outside it was around 27°F (-3°C), and it felt like 20°F (-7°C). Just a normal December night in Michigan. 🥶

Three hours, and nobody got a single notification. No push, no email, nothing.

*Outside temperature: average for my area between 7 and 10 PM, from [Open-Meteo](https://open-meteo.com).*

So that same night I opened the terminal on my home server, asked Claude Code to help me, and built my own alert.

## Doesn't ecobee warn you?

That was my first question. I searched and couldn't find a built-in alert for a thermostat that loses power or drops off the Wi-Fi. Other owners say the same in the forums. In [one thread](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603), a user says ecobee support told them there is no way to alert on that. On the [beestat forum](https://community.beestat.io/t/wifi-connection/234), another owner looked for a Wi-Fi disconnect alert and didn't find one either.

It makes sense when you think about it. When the thermostat is off, it can't tell anybody that it's off. Somebody else has to notice.

## The idea

I already run a small home server with Docker, and an nginx reverse proxy with HTTPS in front of my services. So the plan was simple: put a monitor on that server that checks the thermostat every minute, and if it stops answering, warn me.

[Uptime Kuma](https://github.com/louislam/uptime-kuma) does the checking. [ntfy](https://ntfy.sh) delivers the push notification to the ntfy app on my iPhone, and Gmail sends a copy by email.

The thermostat has no web port open, so the check is a simple ping. It runs every 60 seconds and only alerts after 3 failures in a row, so one lost packet doesn't wake me up at 2 AM. While I was there, I added two other services on my network that I really don't want to lose.

## Why two ntfy servers

This was the part that needed the most thinking.

I host my own ntfy server, so the alerts stay at home. But that server only answers inside my network. When I'm out on 5G, my phone reaches it through a VPN (Cloudflare WARP). If the VPN is off, the detailed alert can't get to me.

So every alert goes out three ways:

1. My own ntfy server gets the full alert, with the device name.
2. The public ntfy.sh server gets a generic heads-up: "Something changed. Connect the VPN and check ntfy." No device name, no IP, nothing useful for a stranger.
3. Gmail gets a copy.

Wherever I am, my phone buzzes. I turn on the VPN, open the app and see the details.

One detail about the iPhone: Apple only lets an app receive notifications through Apple's own push service, and my server has no access to it. ntfy.sh does. So when an alert comes in, my server sends ntfy.sh just a "there's a new message" signal, without the text. ntfy.sh passes that signal through Apple, the app wakes up and downloads the message straight from my server. The alert text never goes through ntfy.sh.

## Keeping it safe

These are the rules I follow on a home server, and the AI followed them because they were already in my notes:

- Both apps listen only on `127.0.0.1`. The only way in is through nginx, with HTTPS (Let's Encrypt).
- ntfy is private by default (`deny-all`). Nobody reads or posts without a login.
- Uptime Kuma has its own ntfy user with a token that can only post, and only to one topic. It can't read anything.
- Passwords and the token live in a file that only root can read. Not in the compose file and not in git.
- The public message says nothing. If you copy this, use a long random topic name on ntfy.sh, because anyone who guesses the name can read it.
- A backup of the nginx config before touching anything.

## The setup

This is the compose file, with my real names swapped for `example.com`:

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

In nginx, ntfy needs buffering off, because the app keeps a long connection open:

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

For the generic heads-up I used Uptime Kuma's Webhook notification, not the Ntfy one, because the Ntfy one always includes the device name. The webhook posts a fixed message:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## How long it took

My first message to the AI was at 11:43 PM. At 11:54 PM both containers were running, with HTTPS, and tested. Around 1 AM everything worked on my phone, including a step by step manual and one bug fixed. All of it in less than an hour and a half.

What the AI did well: it read my server notes first and followed the same pattern as my other services (same folders, same nginx style, same certificate). It created the users and the token, tested every URL from inside the container and wrote the manual. And it showed me the plan before touching anything. I approved it first.

What it got wrong: it told me my web subscription in ntfy was ready, and it wasn't. In ntfy, subscriptions live in each app or browser, so the server can't create them for you. I subscribed myself. Then I got an `HTTP 400 topic invalid` when testing. The AI reproduced the same request from inside the container and showed that the server was fine. The problem was something extra in the topic field. 😅

## Limits

A ping finds a thermostat without power or off the network. It doesn't catch a thermostat that is powered but set to "Off" in the menu. For that you need ecobee's API.

And if the whole server goes down, nothing warns me, because the monitor lives on it. An external heartbeat is next on my list.

## What I take from this

Small problem, real risk, one evening to fix. The AI did the typing and the testing. I made the decisions: what to monitor, what to expose and what goes to a public server.

My advice is the same I always give: learn AI, and start with the problems in your own house. 🙃
