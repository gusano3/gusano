---
title: "Privacidad"
author: "Gusanoide"
draft: false
showHero: true
heroStyle: background
featureimage: "under.jpg"
showDate: false
showPagination: false
---

# Privacidad

Audio Gusano no usa cookies de seguimiento ni analítica de terceros. El sitio es estático y se sirve desde Neocities.

## Fuentes y recursos

Las fuentes (Lexend y Material Icons) se sirven **desde este mismo sitio** (self-hosted). No se hacen peticiones a Google Fonts ni a CDNs de terceros para tipografías.

## Almacenamiento local

El navegador puede guardar preferencias en `localStorage` (tema, reacciones ya dadas). No son cookies ni se envían al servidor.

## Comentarios

Los comentarios se guardan en el repositorio del sitio como archivos JSON con el nombre, mensaje y fecha que ingresás. No se almacena tu dirección IP en el repositorio. El formulario incluye un campo "honeypot" invisible: si se completa, el mensaje se descarta. El servicio de comentarios aplica un límite de tasa por IP; ese contador vive temporalmente en Cloudflare KV (TTL ~120 s) y se borra automáticamente.

## Reacciones

Las reacciones (emojis) se guardan de forma agregada en Cloudflare KV. No se asocian a una persona.

## Terceros que intervienen

- **Cloudflare (Workers/KV):** ejecuta el servicio de comentarios y reacciones. Puede registrar IP y metadatos de la request según su política de privacidad.
- **YouTube:** los videos embebidos usan `youtube-nocookie.com` y solo cargan el reproductor cuando hacés clic. Al reproducir, YouTube puede establecer cookies y registrar tu IP.
- **Imágenes externas:** si un comentario inserta una URL de imagen, esa imagen se carga desde el servidor de origen al visualizar la página.
- **Neocities:** alojamiento del sitio; puede registrar logs de acceso.

## Cookies

El sitio no usa cookies propias. Terceros (YouTube) pueden usarlas al reproducir un video.

## Derechos

Podés pedir la eliminación de un comentario escribiendo a escalofrioexistencial@tuta.io. Al comentar aceptás que tu nombre y mensaje se publiquen en el sitio.

## Cambios

Esta política puede actualizarse. La versión vigente es la publicada en esta página.

## Contacto

Para consultas sobre privacidad: escalofrioexistencial@tuta.io