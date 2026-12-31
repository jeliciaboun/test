# Hercules — Musculation (PWA)

Application web mobile-first de suivi de séances de musculation, prête à être déposée sur GitHub et déployée sur Cloudflare Pages.

## Fichiers inclus
- `index.html` : application complète (thème sombre, 4 onglets, chronomètre de repos, records personnels, graphiques, sauvegarde JSON).
- `manifest.json` : configuration PWA pour l'installation sur Chrome Android.
- `sw.js` : Service Worker pour le fonctionnement hors-ligne.
- `_headers` : règles de cache et de sécurité pour Cloudflare Pages.
- `icon-192.png` / `icon-512.png` : icônes d'application.

## Déploiement rapide
1. Dépose tous ces fichiers **à la racine** d'un dépôt GitHub.
2. Sur Cloudflare → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Sélectionne ton dépôt :
   - Framework preset : `None`
   - Build command : *(vide)*
   - Build output directory : `/`
4. Clique sur **Save and Deploy**.
