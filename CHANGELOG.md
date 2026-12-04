# Cambios

Todos los cambios de este paquete se anotan aquí. El formato sigue
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones,
[Semantic Versioning](https://semver.org/lang/es/).

## [Sin publicar]

## [1.1.0] - 2026-12-04

### Seguridad

- `guzzlehttp/guzzle` exige 7.15.2 o 8.0.1 como mínimo, que cierran
  GHSA-v5mv-p594-2x33 y los avisos medios de cookies y proxy. Guzzle 6 deja
  de aceptarse porque no recibe esos parches.

## [1.0.1] - 2026-11-15

### Cambiado

- El paquete se publica en Packagist como `abitechdev/antibot-laravel`.
  Quien lo instalaba como `abitech/antibot-laravel` desde GitHub cambia el
  nombre en su `composer.json`.

### Corregido

- `guzzlehttp/guzzle` queda declarado como dependencia. El cliente HTTP de
  Laravel lo necesita y antes solo funcionaba si la app ya lo traía.

## [1.0.0] - 2026-06-24

### Agregado

- Validación de Cloudflare Turnstile, Google reCAPTCHA v2 y reCAPTCHA v3 con
  una sola API.
- Regla `AntiBotRule`, middleware `antibot` y fachada `AntiBot`.
- Comprobación de la acción del token y del puntaje mínimo de reCAPTCHA v3.
- Variable `ANTIBOT_ENABLED` para apagar la verificación en las pruebas.
- Mensajes de error en español.

### Corregido

- `AntiBotRule` implementa la interfaz `Rule` de Laravel.
