# Veille techno

Revue de presse techno quotidienne en français, pour téléphone et ordinateur.

- Les sujets les plus suivis en tête, d'après les votes Hacker News
- Un résumé en points essentiels à l'ouverture de chaque article, puis un lien vers la source
- Filtres par thème, recherche, articles enregistrés, choix des sources, mode sombre

## Fichiers

- `index.html` : tout le site (HTML, CSS et JavaScript, sans étape de build)
- `jours.json` : copie des articles, une entrée par jour

## Lancer en local

```bash
python3 -m http.server 8000
```

Ouvrez ensuite http://localhost:8000. Un double-clic sur `index.html` ne suffit pas, car le navigateur bloque alors la lecture de `jours.json`.

## Mise à jour des articles

La collecte quotidienne alimente la version hébergée sur Claude, pas ce dépôt : `jours.json` est une copie du 22 décembre 2026.
Ici, les articles enregistrés restent dans le navigateur de chaque appareil.

## Sources

Next, CERT-FR, CNIL, BleepingComputer, MIT Technology Review, IEEE Spectrum, TechCrunch, InfoQ, Cloudflare Blog, Quanta Magazine.
Titres et résumés rédigés par Claude : vérifiez les détails importants dans l'article d'origine.
