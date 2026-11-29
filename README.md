# HomeLink.ci

Application immobilière française pensée pour la Côte d’Ivoire, publiée sur GitHub Pages avec Firebase Authentication et Cloud Firestore.

## Fonctionnalités disponibles

- Interface responsive inspirée des applications iOS récentes, avec thème clair/sombre et navigation mobile.
- Catalogue de biens ivoiriens avec recherche texte, filtres par type, ville et budget, vue cartes et carte stylisée.
- Fiches détaillées avec caractéristiques, conseiller, lien WhatsApp et demande de visite.
- Authentification réelle par Google et par e-mail/mot de passe via Firebase Authentication.
- Création de compte, connexion, déconnexion et réinitialisation du mot de passe.
- Profils utilisateur enregistrés dans Firestore.
- Favoris synchronisés dans Firestore lorsqu’un utilisateur est connecté, avec repli local hors connexion.
- Demandes de visite persistées dans la collection Firestore `visitRequests`.
- Assistant d’estimation en quatre étapes, calcul indicatif par ville, type et surface.
- Formules Découverte, Confiance et Signature, newsletter et notifications toast.
- Manifeste PWA et service worker versionné pour éviter le cache d’anciennes ressources.

## Configuration Firebase

Projet Firebase : `homelink-ci-immobilier-2026`.

Les clés de configuration Web Firebase présentes dans `app.js` sont des identifiants publics destinés au navigateur. La protection des données est assurée par les règles Firestore et les fournisseurs d’authentification.

Les règles Firestore autorisent chaque utilisateur à lire et modifier uniquement son profil, à créer des demandes de visite pour son propre compte et à lire ses propres demandes. Les annonces publiques sont en lecture seule depuis le navigateur.

Google et e-mail/mot de passe sont actifs. Facebook et Apple ne sont pas annoncés comme actifs tant que leurs applications OAuth et leurs identifiants fournisseurs ne sont pas configurés dans Firebase.

## Publication

Le dépôt est publié avec GitHub Pages depuis la branche `main`, dossier racine `/` :

https://awakesmith083-web.github.io/Homelink.ci/

Le domaine `awakesmith083-web.github.io` est autorisé dans Firebase Authentication pour les redirections OAuth.

## Limites actuelles

La newsletter et les formules restent des parcours locaux, sans paiement ni envoi d’e-mail réel. Le catalogue est encore fourni par les données du frontend ; un back-office d’annonces et un espace conseiller pourront être ajoutés ensuite. Les estimations sont indicatives et ne constituent pas une expertise immobilière.

## Développement local

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.
