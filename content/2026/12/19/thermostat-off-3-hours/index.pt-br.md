---
title: "Meu Termostato Ficou Desligado 3 Horas no Inverno de Michigan. Agora Meu Celular Me Avisa"
date: "2026-12-19T01:00:00-05:00"
slug: termostato-desligado-3-horas-agora-o-celular-avisa
description: "Alguém esbarrou no termostato, o aquecimento ficou desligado das 19h às 22h e ninguém recebeu alerta. Com IA, montei um monitor self-hosted com Uptime Kuma e ntfy numa noite."
tags:
- faca-voce-mesmo
- inteligencia-artificial
- automacao
featured: true
draft: false
---

Ontem alguém esbarrou o ombro no termostato e ele desligou.

O aquecimento ficou desligado das 19h até as 22h. Lá fora fazia uns -3°C (27°F), com sensação térmica de -7°C (20°F). Uma noite normal de dezembro em Michigan. 🥶

Três horas, e ninguém recebeu nenhuma notificação. Nem push, nem e-mail, nada.

*Temperatura externa: média da minha região entre 19h e 22h, segundo o [Open-Meteo](https://open-meteo.com).*

Então, na mesma noite, abri o terminal do meu servidor de casa, pedi ajuda para o Claude Code e montei meu próprio alerta.

## O ecobee não avisa?

Essa foi a minha primeira pergunta. Pesquisei e não encontrei nenhum alerta nativo para quando o termostato perde energia ou cai do Wi-Fi. Outros donos dizem a mesma coisa nos fóruns. Em [um tópico](https://community.sharptools.io/t/ecobee-losing-power-how-to-alert-on-that/12603), um usuário conta que o suporte da ecobee disse que não existe jeito de alertar isso. No [fórum do beestat](https://community.beestat.io/t/wifi-connection/234), outro dono procurou um alerta de Wi-Fi desconectado e também não achou.

Faz sentido quando você pensa. Se o termostato está desligado, ele não consegue avisar ninguém que está desligado. Alguém de fora precisa perceber.

## A ideia

Eu já tenho um servidor pequeno em casa com Docker, e um nginx como reverse proxy com HTTPS na frente dos serviços. O plano foi simples: colocar nesse servidor um monitor que verifica o termostato a cada minuto e, se ele parar de responder, me avisa.

O [Uptime Kuma](https://github.com/louislam/uptime-kuma) faz a verificação. O [ntfy](https://ntfy.sh) entrega o push no app do ntfy no meu iPhone, e o Gmail manda uma cópia por e-mail.

O termostato não tem nenhuma porta web aberta, então a verificação é um ping simples. Roda a cada 60 segundos e só alerta depois de 3 falhas seguidas, para um pacote perdido não me acordar às 2 da manhã. Já que estava lá, adicionei mais dois serviços da minha rede que eu não quero perder de jeito nenhum.

## Por que dois servidores ntfy

Essa foi a parte que exigiu mais reflexão.

Eu hospedo meu próprio servidor ntfy, então os alertas ficam em casa. Só que esse servidor só responde dentro da minha rede. Quando estou na rua, no 5G, o celular chega nele pela VPN (Cloudflare WARP). Se a VPN estiver desligada, o alerta detalhado não chega.

Então cada alerta sai por três caminhos:

1. Meu servidor ntfy recebe o alerta completo, com o nome do dispositivo.
2. O servidor público ntfy.sh recebe um aviso genérico: "Algo mudou. Conecte a VPN e veja o ntfy." Sem nome de dispositivo, sem IP, nada útil para um estranho.
3. O Gmail recebe uma cópia.

Onde eu estiver, o celular vibra. Ligo a VPN, abro o app e vejo os detalhes.

Um detalhe sobre o iPhone: a Apple só deixa um app receber notificação pelo serviço de push dela, e o meu servidor não tem acesso a esse serviço. O ntfy.sh tem. Então, quando chega um alerta, meu servidor manda para o ntfy.sh só um sinal de "tem mensagem nova", sem o texto. O ntfy.sh repassa esse sinal pela Apple, o app acorda e baixa a mensagem direto do meu servidor. O texto do alerta nunca passa pelo ntfy.sh.

## Segurança

Estas são as regras que sigo no servidor de casa, e a IA seguiu porque elas já estavam nas minhas anotações:

- Os dois apps escutam só em `127.0.0.1`. A única entrada é pelo nginx, com HTTPS (Let's Encrypt).
- O ntfy é privado por padrão (`deny-all`). Ninguém lê nem publica sem login.
- O Uptime Kuma tem um usuário próprio no ntfy, com um token que só pode publicar, e só em um tópico. Ele não lê nada.
- Senhas e token ficam num arquivo que só o root lê. Nem no compose, nem no git.
- A mensagem pública não diz nada. Se você copiar isso, use um nome de tópico longo e aleatório no ntfy.sh, porque quem adivinhar o nome consegue ler.
- Backup da configuração do nginx antes de mexer em qualquer coisa.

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

No nginx, o ntfy precisa de buffering desligado, porque o app mantém uma conexão longa aberta:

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

Para o aviso genérico usei a notificação Webhook do Uptime Kuma, e não a Ntfy, porque a Ntfy sempre inclui o nome do dispositivo. O webhook publica uma mensagem fixa:

```json
{"topic":"<long-random-topic>","title":"Home alert","message":"Something changed. Connect the VPN and check ntfy.","priority":4}
```

## Quanto tempo levou

Minha primeira mensagem para a IA foi às 23h43. Às 23h54 os dois containers estavam rodando, com HTTPS, e testados. Por volta de 1h da manhã tudo funcionava no celular, incluindo um manual passo a passo e um bug resolvido. Tudo em menos de uma hora e meia.

O que a IA fez bem: leu minhas anotações do servidor primeiro e seguiu o mesmo padrão dos outros serviços (mesmas pastas, mesmo estilo de nginx, mesmo certificado). Criou os usuários e o token, testou cada URL de dentro do container e escreveu o manual. E me mostrou o plano antes de mexer em qualquer coisa. Eu aprovei primeiro.

O que ela errou: disse que minha assinatura no ntfy web estava pronta, e não estava. No ntfy, as assinaturas ficam em cada app ou navegador, então o servidor não consegue criar para você. Eu mesmo assinei. Depois, testando, recebi um `HTTP 400 topic invalid`. A IA repetiu a mesma requisição de dentro do container e mostrou que o servidor estava certo. O problema era algo a mais no campo do tópico. 😅

## Limites

Um ping descobre um termostato sem energia ou fora da rede. Ele não pega um termostato ligado mas colocado em "Off" no menu. Para isso precisa da API da ecobee.

E se o servidor inteiro cair, nada me avisa, porque o monitor mora nele. Um heartbeat externo é o próximo da lista.

## O que eu tiro disso

Problema pequeno, risco real, uma noite para resolver. A IA digitou e testou. Eu tomei as decisões: o que monitorar, o que expor e o que vai para um servidor público.

Meu conselho é o mesmo de sempre: aprenda IA, e comece pelos problemas da sua própria casa. 🙃
