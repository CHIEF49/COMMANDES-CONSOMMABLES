# Commande consommables

Application web d'une seule page pour gérer la liste de commande des consommables de l'atelier, partagée avec toute l'équipe.

## Fonctionnement

Interface dans le même style que l'appli GESTION-STOCK (en-tête KITVIA, bandeau bleu marine, pastilles et photos des machines).

- **Commande** : la commande en cours, avec indicateurs (références, quantité totale, machines), quantité, retrait (avec Annuler), ajout rapide par recherche, bon de commande PDF et « Vider la commande ».
- **Catalogue** : toutes les pièces, recherche, filtre par machine et par fabricant, ajout à la commande avec choix de la quantité, création / modification / suppression de pièce.
- **Machines** : les pièces regroupées par machine (classées par fabricant), pour préparer la commande appareil par appareil.
- **Ctrl K** (ou la loupe) : recherche express pour ajouter une pièce de n'importe où.
- Sur téléphone, barre de navigation en bas de l'écran.

## Fichiers

- `index.html` : toute l'application (HTML, CSS, JavaScript ; logo du PDF intégré).
- `logo.png` : logo KITVIA affiché dans l'en-tête et l'écran de connexion.
- `images/machines/` : photos des machines.
- `images/fabricants/` : logos des fabricants (filtres du catalogue, liste et fiche des machines).
- `logo-appli.svg` (source) et `logo-appli-1024.png` : logo de l'appli (cercle KITVIA + chariot de commande).
- `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : icônes de l'appli (onglet, bureau, écran d'accueil du téléphone).
- `manifest.webmanifest` et `sw.js` : installation de l'appli sur PC et téléphone, ouverture sans réseau.
- `firebase-config.js` : la configuration Firebase du projet (à remplir).
- `firebase.json`, `.firebaserc`, `firestore.rules` : hébergement Firebase et règles de la base.
- `outils/import-catalogue.html` et `outils/catalogue.json` : import du catalogue (251 pièces) dans Firestore.
- `.github/workflows/firebase.yml` : mise en ligne automatique sur Firebase à chaque modification.

## Mise en place sur Firebase (une seule fois)

1. **Créer le projet** sur https://console.firebase.google.com (ou reprendre un projet existant).
2. **Créer la base** : menu *Firestore Database* → *Créer une base de données* → mode production, région `europe-west`.
3. **Ajouter une application Web** : ⚙️ *Paramètres du projet* → *Vos applications* → icône `</>`. Copier l'objet `firebaseConfig` dans `firebase-config.js` (à la place de `null`).
4. **Indiquer l'identifiant du projet** dans `.firebaserc` (à la place de `VOTRE-ID-PROJET`).
5. **Donner la clé à GitHub** : ⚙️ *Paramètres du projet* → *Comptes de service* → *Générer une nouvelle clé privée*. Dans GitHub : *Settings* → *Secrets and variables* → *Actions* → *New repository secret*, nom `FIREBASE_SERVICE_ACCOUNT`, valeur = tout le contenu du fichier JSON téléchargé.
6. Envoyer les modifications sur `main` : l'application et les règles sont mises en ligne automatiquement (onglet *Actions* de GitHub).
7. **Importer le catalogue** : ouvrir `https://consommables-e2efa.web.app/outils/import-catalogue.html` et cliquer sur *Importer le catalogue*.

## Accès par mot de passe

L'application hébergée sur Firebase demande un mot de passe unique, partagé par l'équipe.
Il s'agit du mot de passe du compte Firebase `equipe@consommables-e2efa.app` (Authentication → Utilisateurs).
Les règles (`firestore.rules`) n'autorisent la lecture et la modification de la liste qu'à ce compte : sans le mot de passe, la base est inaccessible.

Mise en place (une fois) :
1. Authentication → Commencer → Méthode de connexion : activer **Adresse e-mail/Mot de passe**.
2. Authentication → Utilisateurs → Ajouter un utilisateur : `equipe@consommables-e2efa.app` + le mot de passe choisi.
3. Firestore Database → Règles : coller le contenu de `firestore.rules`, puis Publier.

Pour changer le mot de passe : Authentication → Utilisateurs → menu ⋮ du compte → Réinitialiser le mot de passe… ou supprimer et recréer le compte avec le nouveau mot de passe.

## Remarque

L'application fonctionne aussi comme artefact claude.ai : elle utilise alors la base de claude.ai au lieu de Firebase.
