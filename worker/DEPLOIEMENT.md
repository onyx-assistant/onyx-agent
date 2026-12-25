# Déploiement du Worker onyx-agent

Déploiement par **Cloudflare Workers Builds**, connecté au dépôt GitHub `onyx-assistant/onyx-agent` (24 décembre 2026).

- Dépôt : `onyx-assistant/onyx-agent`, branche de production `main`.
- Répertoire racine du build : `/worker` (contient `wrangler.toml`, `src/index.js`, `src/persona.js`).
- Commande de déploiement : `npx wrangler deploy` ; aucune commande de build.
- Chaque poussée sur `main` redéploie le Worker.
- Application GitHub « Cloudflare Workers and Pages » installée sur ce seul dépôt.

Le persona du chatbot est `worker/src/persona.js` (v2, règle « technique et projet seulement »).
