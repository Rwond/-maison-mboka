# Maison Mboka — déploiement Cloudflare Pages

Ce projet est un site statique : HTML, CSS et JavaScript dans `index.html`, avec les médias dans `assets/`.
Il n'a pas besoin de Node.js, de `npm install`, ni de commande de build.

## 1. Préparer le dépôt GitHub

Décompressez l'archive, ouvrez un terminal dans le dossier `maison-mboka` (celui qui contient `index.html`), puis exécutez :

```bash
git init
git add .
git commit -m "Initialisation du site Maison Mboka"
git branch -M main
git remote add origin https://github.com/VOTRE-PSEUDO/maison-mboka.git
git push -u origin main

git switch -c public
git push -u origin public
```

Remplacez `VOTRE-PSEUDO` par votre nom d'utilisateur GitHub et créez au préalable le dépôt GitHub vide nommé `maison-mboka` (sans README, licence ni .gitignore générés par GitHub).

La branche `public` sera créée localement puis publiée sur GitHub par `git push -u origin public`.

Si vous avez déjà initialisé le dépôt et créé `main`, ne relancez pas `git init` : exécutez seulement les commandes de branche et de push adaptées.

## 2. Publier sur Cloudflare Pages

1. Connectez-vous au tableau de bord Cloudflare.
2. Ouvrez **Workers & Pages** puis **Create application** / **Create**.
3. Choisissez **Pages**, puis **Connect to Git**.
4. Autorisez GitHub et sélectionnez le dépôt `maison-mboka`.
5. Dans la configuration de build, choisissez :
   - **Production branch** : `public`
   - **Framework preset** : `None`
   - **Build command** : laissez le champ vide
   - **Build output directory** : `.`
   - **Root directory** : laissez la valeur par défaut (racine du dépôt).
6. Lancez le déploiement.

Cloudflare publiera le contenu de la branche `public`. Les prochains `git push` sur cette branche déclencheront automatiquement un nouveau déploiement de production. Les push sur `main` pourront servir aux aperçus de prévisualisation.

## 3. Avant d'ouvrir le site au public

Le site est techniquement déployable, mais certains contenus sont encore des exemples à personnaliser dans `index.html` :

- Le numéro WhatsApp `242060000000` (dans `CONFIG.whatsapp`) et le numéro affiché dans la section Contact.
- L'adresse e-mail `contact@maisonmboka.com`.
- Les liens Instagram, TikTok et Facebook.
- Les prix, plats, horaires, adresse précise et textes de présentation.
- Les photos Unsplash provisoires.

Le formulaire de réservation est actuellement une démonstration : il affiche un message de confirmation dans le navigateur, mais n'enregistre ni n'envoie réellement la réservation. La commande, elle, prépare un message WhatsApp ; elle dépend donc du vrai numéro WhatsApp configuré.

## 4. Particularités techniques

- Le site utilise Tailwind CSS via CDN et Google Fonts : une connexion Internet est nécessaire pour charger ces ressources.
- Les photos externes Unsplash nécessitent également Internet.
- Aucun serveur ni base de données n'est requis pour servir les pages statiques.
- Le fichier `_headers` ajoute quelques en-têtes HTTP et une politique de cache pour les ressources du dossier `assets/`.

## 5. Mettre à jour le site

Après vos modifications :

```bash
git add .
git commit -m "Mise à jour du site"
git push
```

Vérifiez que vous êtes bien sur la branche `public` avant le push de production :

```bash
git branch
git switch public
git push
```
