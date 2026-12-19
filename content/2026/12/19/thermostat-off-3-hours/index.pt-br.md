---
title: "O Aquecimento Ficou Desligado 3 Horas e Ninguém Recebeu Alerta. Então Montei Um com IA"
date: "2026-12-19T01:00:00-05:00"
slug: termostato-desligado-3-horas-agora-o-celular-avisa
description: "Alguém esbarrou no nosso termostato, o aquecimento ficou desligado das 19h às 22h e ninguém recebeu alerta. Então pedi ajuda pra IA e montei um com Uptime Kuma e ntfy."
tags:
- faca-voce-mesmo
- inteligencia-artificial
- automacao
featured: true
draft: false
---

Ontem alguém esbarrou o ombro no nosso termostato e ele desligou. Isso foi às 19h. A gente só percebeu às 22h.

Lá fora fazia uns -3°C (27°F), com sensação de -7°C (20°F). Michigan em dezembro, né 🥶

*(Temperatura externa: média da minha região entre 19h e 22h, segundo o [Open-Meteo](https://open-meteo.com).)*

Três horas sem aquecimento e nenhuma notificação. Nem push, nem e-mail, nada.

## O ecobee não avisa?

Essa também foi a minha primeira pergunta. Pesquisei e não achei nenhum alerta nativo pra quando o termostato perde energia ou cai do Wi-Fi. [Neste tópico](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603) um usuário conta que o suporte da ecobee disse que não tem como, e no [fórum do beestat](https://community.beestat.io/t/wifi-connection/234) outro dono procurava a mesma coisa e não achou.

Pensando bem, faz sentido. Se o termostato está desligado, ele não consegue te mandar "ei, desliguei" 😂 Alguém de fora precisa ficar de olho.

## Então pedi pra IA

Era quase meia-noite. Abri o terminal do meu servidor de casa e pedi pro Claude Code me ajudar a montar meu próprio alerta, seguindo as mesmas regras que eu já uso pra tudo nesse servidor.

O [Uptime Kuma](https://github.com/louislam/uptime-kuma) pinga o termostato a cada minuto. Se o ping falhar 3 vezes seguidas, ele manda o alerta (3 vezes pra um pacote perdido não me acordar às 2 da manhã). O [ntfy](https://ntfy.sh) entrega no meu iPhone e o Gmail manda uma cópia. Já que estava lá, coloquei mais dois serviços da minha rede que eu não quero perder de jeito nenhum.

Aliás, o termostato não tem nenhuma porta web aberta, então o ping era a única opção.

## Por que dois servidores ntfy

Essa parte levou mais tempo pra pensar do que pra montar.

Eu rodo meu próprio servidor ntfy em casa, então meus alertas ficam comigo. O problema é que esse servidor só responde dentro da minha rede. No 5G o celular chega lá pela VPN (Cloudflare WARP), e se a VPN estiver desligada, o alerta nunca chega.

Então cada alerta sai por três caminhos. Meu ntfy recebe a mensagem completa, com o nome do dispositivo. O ntfy.sh público recebe só um genérico "algo mudou, conecta a VPN e olha o ntfy", sem nome de dispositivo e sem IP. O Gmail recebe uma cópia. Onde eu estiver, o celular vibra, ligo a VPN e vejo o que aconteceu.

Um detalhe sobre o iPhone: a Apple só deixa um app receber notificação pelo serviço de push dela, e o meu servidor não tem acesso a esse serviço. O ntfy.sh tem. Então, quando chega um alerta, meu servidor manda para o ntfy.sh só um sinal de "tem mensagem nova", sem o texto. O ntfy.sh repassa esse sinal pela Apple, o app acorda e baixa a mensagem direto do meu servidor. O texto do alerta nunca passa pelo ntfy.sh.

## A parte de segurança

Eu ligo muito pra isso num servidor de casa. Essas regras já estavam nas minhas anotações, então a IA seguiu:

- Os dois apps escutam só em `127.0.0.1`. A única entrada é o nginx, com HTTPS (Let's Encrypt).
- O ntfy é privado por padrão (`deny-all`). Ninguém lê nem publica sem login.
- O Uptime Kuma tem um usuário próprio no ntfy, com um token que só publica em um tópico. Ele não lê nada.
- Senhas e token ficam num arquivo que só o root lê. Nem no compose, nem no git.
- Se for copiar, use um nome de tópico longo e aleatório no ntfy.sh. Quem adivinhar o nome consegue ler.
- Backup da configuração do nginx antes de mexer em qualquer coisa. Sempre.

## A configuração

Este é o compose, com meus nomes reais trocados por `example.com`:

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

Os usuários e o token do ntfy são poucos comandos:

```bash
docker exec -it ntfy ntfy user add me                       # my phone
docker exec -it ntfy ntfy user add kuma                     # Uptime Kuma
docker exec ntfy ntfy access me alerts read-write
docker exec ntfy ntfy access kuma alerts write-only
docker exec ntfy ntfy token add --label uptime-kuma kuma    # paste this token into Uptime Kuma
```

No nginx, o ntfy precisa de buffering desligado porque o app mantém uma conexão longa aberta:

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

Pra mensagem genérica usei a notificação Webhook do Uptime Kuma. A de Ntfy sempre coloca o nome do dispositivo no texto, e eu não queria isso num servidor público:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## Quanto tempo levou

Minha primeira mensagem pra IA foi às 23h43. Às 23h54 os dois containers estavam rodando, com HTTPS, testados. Lá pela 1h da manhã tudo funcionava no celular, com um manual passo a passo e um bug resolvido. Menos de uma hora e meia.

Gostei que ela leu minhas anotações do servidor primeiro e fez tudo igual aos meus outros serviços: mesmas pastas, mesmo estilo de nginx, mesmo certificado. Testou cada URL de dentro do container e me mostrou o plano antes de mexer em qualquer coisa.

Também errou, claro. Disse que minha assinatura no ntfy estava pronta, e não estava. As assinaturas ficam em cada app ou navegador, então o servidor não consegue criar pra você. Eu mesmo assinei. Depois, testando, recebi um `HTTP 400 topic invalid`. A IA mandou a mesma requisição de dentro do container, o servidor estava ok, e o problema era algo a mais que eu tinha colocado no campo do tópico. Culpa minha 😂

## O que ele não pega

Um ping descobre um termostato sem energia ou fora da rede. Se alguém colocar em "Off" no menu e ele continuar ligado na energia, o ping não vê. Pra isso precisa da API da ecobee.

E se o meu servidor cair, nada me avisa, porque o monitor mora nele também. Um heartbeat externo é o próximo da lista.

Meu conselho é o mesmo de sempre: aprenda IA, e comece pelos problemas da sua própria casa. Se tentar montar algo assim e travar, me chama. Tô aqui 🙃
