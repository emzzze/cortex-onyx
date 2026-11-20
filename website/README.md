# CortexOnyx landing page — hardened container package

Prepared Thursday 19 November 2026, at Em's direction: "Prépare le conteneur durci ce soir, déploiement plus tard en session planifiée."
Status: PREPARED ONLY. Nothing here has touched the VPS. Deployment is a planned session on Em's explicit go, per her escalation rule.

## What is in this package

- `site/index.html` — the exported static page (French master copy, clear title headline, current design). Exported 19 Nov 2026, 833,597 bytes, assets inlined, lang fr verified in the file.
- `Dockerfile` — official NGINX unprivileged image, pinned (1.31.9-alpine; verify the tag at deploy, fallback 1.30.7-alpine). Runs as uid 101, never root.
- `nginx.conf` — hardened server block: security headers including CSP, GET and HEAD only, hidden files denied, server version hidden, health endpoint at /healthz.
- `docker-compose.cortexonyx.yml` — the service definition to add at deploy: read only filesystem, all capabilities dropped, no new privileges, 128 MB memory cap, no public ports, reachable only inside the stack network.

## How it will be served (deploy session)

1. Copy this package to the VPS (its own folder, separate from the Logique Onyx checkout).
2. Run the deploy checks in the compose file (network name, image tag).
3. Build and start only this service: `docker compose -f docker-compose.cortexonyx.yml up -d --build`
4. Add a server block to the EXISTING onyx-nginx config for cortexonyx.com proxying to `http://cortexonyx-web:8080`, with the usual proxy headers. Reload NGINX. This is the one edit to existing infrastructure; it gets Em's go on the day, separately stated.
5. Cloudflare: point cortexonyx.com DNS at the VPS origin (same origin as logiqueonyx.com), SSL mode Full (Strict), matching the existing setup.
6. Verify out loud, together: page loads over HTTPS, brain animates, CSP does not block the canvas script (check browser console), headers present (curl -I), form button opens the prefilled email, health endpoint answers inside the stack only.
7. Rollback if anything is off: remove the new server block, reload NGINX, `docker compose -f docker-compose.cortexonyx.yml down`. The Logique Onyx services are never restarted by this package.

## Known open items at deploy

- Portes ouvertes section is NOT in the exported page yet (draft text lives in the French master copy file, awaiting Em's final edit). Re-export after it is added, then rebuild the image.
- The contact form is a mailto by design for now (honest static behaviour). Real form delivery is separate planned work, already on Em's website priority list.
- CSP allows inline script and style because the exported page inlines its assets. If a future export moves assets to files, tighten CSP at that time.
