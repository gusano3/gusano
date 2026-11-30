# Pasos pendientes de endurecimiento (privacidad / anti-bot / seguridad)

Documento de seguimiento para aplicar luego. Los cambios base ya están en el repo.

## 1. Activar Cloudflare Turnstile (anti-bot fuerte)
1. Crear un sitio en Cloudflare Turnstile (dominio audiogusano.neocities.org).
2. Copiar la **site key**.
3. En `config/_default/params.toml`, completar:
   ```toml
   [comments]
   turnstileSiteKey = "TU_SITE_KEY"
   ```
4. Copiar el **secret key**.
5. Guardarlo en el worker:
   ```bash
   wrangler secret put TURNSTILE_SECRET --config wrangler.comments.toml
   ```
6. Redeploy del worker de comentarios:
   ```bash
   wrangler deploy --config wrangler.comments.toml
   ```
7. Build/deploy del sitio (GitHub Actions o local) para que el widget se renderice.

## 2. Pasar CSP de Report-Only a enforce
1. Monitorear la consola del navegador por violaciones durante unos días.
2. En `layouts/partials/head.html`, cambiar:
   - `Content-Security-Policy-Report-Only` → `Content-Security-Policy`
3. Rebuild y probar formularios, comentarios, videos, pepe emojis.
4. Si algo se rompe, volver a Report-Only y ajustar dominios.

## 3. Cloudflare Rate Limiting (además del contador KV)
1. En el dashboard de Cloudflare, crear reglas de Rate Limiting para:
   - POST al worker de comentarios
   - GET `/reactions`
2. Límite sugerido: 10 req/min por IP.
3. Acción: bloquear (429) por 60 s.

## 4. Rotación de secretos
1. Rotar `GITHUB_PAT` (fine-grained, solo `contents: write` sobre los repos necesarios).
2. Actualizarlo en ambos workers:
   ```bash
   wrangler secret put GITHUB_PAT --config wrangler.comments.toml
   wrangler secret put GITHUB_PAT --config wrangler.toml
   ```
3. Redeploy ambos workers.

## 5. Mantenimiento anual
1. Actualizar `static/.well-known/security.txt` (`Expires`) antes de 2027-12-31.
2. Revisar `robots.txt` y meta `noai` si cambian políticas.
3. Revisar dependencias (Hugo pineado a 0.170.1) y actualizar deliberadamente.

## 6. Verificaciones rápidas
```bash
hugo --minify
node --check worker.js
node --check worker-flyers.js
python3 scripts/check-links.py --offline
```

## Notas
- Sin Turnstile configurado, el worker salta la verificación (no rompe comentarios).
- La CSP actual permite `challenges.cloudflare.com` para Turnstile.
- Transparencia de privacidad: solo en el footer, sin enlaces en comentarios.