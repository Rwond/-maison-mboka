# Déploiement Maison Mboka sur Cloudflare Pages

Projet statique HTML/CSS/JavaScript, sans étape de compilation.

- Framework preset : None
- Build command : laisser vide
- Build output directory : `.`
- Production branch : `public`

Après avoir créé le dépôt GitHub et configuré le remote :

```powershell
git init
git add .
git commit -m "Amélioration UI UX Maison Mboka"
git branch -M main
git remote add origin https://github.com/Rwond/-maison-mboka.git
git push -u origin main
git switch -c public
git push -u origin public
```

Pour les mises à jour ultérieures sur la branche de production :

```powershell
git add .
git commit -m "Mise à jour du site Maison Mboka"
git push origin public
```

Le site comprend maintenant une politique de confidentialité (`confidentialite.html`), une politique de cookies (`cookies.html`), un choix de thème clair/sombre et un bandeau de consentement. Les formulaires et coordonnées sont encore à connecter/vérifier avant exploitation réelle.
