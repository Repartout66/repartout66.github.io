# Repartout66 — Site vitrine

Site vitrine statique (HTML/CSS/JS) pour la boutique de dépannage informatique Repartout66.

## Contenu

- `index.html` — page d'accueil (présentation, 6 carrés de prestations)
- `ordinateur-fixe.html`, `montage-pc.html`, `pc-portable.html`, `mac.html`, `ps5.html`, `pihole.html` — une page dédiée par catégorie de prestation, chacune listant les interventions possibles
- `contact.html` — page de contact avec formulaire
- `confidentialite.html` — page de confidentialité / RGPD (accessible depuis le pied de page de chaque page)
- `style.css` — feuille de style unique du site (version ordinateur + version téléphone)
- `menu.js` — ouverture du menu sur téléphone

Aucune dépendance à installer : c'est du HTML/CSS/JS pur, compatible avec GitHub Pages tel quel.

## Formulaire de contact (Formspree)

Le formulaire de `contact.html` est déjà relié à votre formulaire Formspree (`https://formspree.io/f/mrpbbzpk`). Formspree vous enverra un email de confirmation lors du tout premier envoi : validez-le pour activer la réception des demandes.

## Déploiement sur GitHub Pages

Pour obtenir une URL courte (`https://morarulequag.github.io/`, sans rien après le domaine), le dépôt doit s'appeler **exactement** `MoraruLeQuag.github.io` — c'est-à-dire votre nom d'utilisateur GitHub suivi de `.github.io`. Un dépôt nommé différemment (par exemple `repartout.github.io`) fonctionne aussi, mais le site sera alors accessible sur une URL plus longue de la forme `https://morarulequag.github.io/repartout.github.io/`.

1. Créez le dépôt sur GitHub avec le nom `MoraruLeQuag.github.io`, ou renommez-le ainsi s'il existe déjà (**Settings > repository name**).
2. Placez tous les fichiers de ce dossier à la racine du dépôt (les 6 pages de prestations, `contact.html`, `confidentialite.html`, `style.css`, `README.md`).
3. Poussez-les sur la branche `main` :
   ```bash
   git init
   git remote add origin https://github.com/MoraruLeQuag/MoraruLeQuag.github.io.git
   git add .
   git commit -m "Site vitrine Repartout66"
   git branch -M main
   git push -u origin main
   ```
4. Dans les paramètres du dépôt GitHub (**Settings > Pages**), vérifiez que la source est bien la branche `main` et le dossier `/root`.
5. Le site sera accessible à l'adresse `https://morarulequag.github.io/` après quelques minutes.

## Personnalisation rapide

- **Couleurs** : modifiables dans les variables en haut de `style.css` (`--blue`, `--green`, etc.).
- **Prestations** : chaque carré est un `<a class="tile">` dans `index.html` ; le contenu détaillé de chaque catégorie se modifie dans sa page dédiée (`ordinateur-fixe.html`, etc.), dans la liste `<ul class="check-list">`.
- **Photo de profil** : le badge rond "G" dans la section "Qui suis-je" peut être remplacé par une vraie photo en changeant le contenu de `.about-badge` dans `index.html`.
