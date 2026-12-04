---
layout: post
title: "Mi primer contenedor Docker"
date: 2026-10-15 19:00:00
categories: contenedores
tags: [docker, nginx]
---

Levantamos un servidor Nginx dentro de un contenedor en un solo comando.

## Arrancar el contenedor

```bash
docker run -d --name web -p 8080:80 nginx
curl -I http://localhost:8080
```

## Cómo funciona

![Foto de docker]({{ "/assets/img/docker.png" | relative_url }})