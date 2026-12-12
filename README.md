# NOËL ♡ — version gratuite (Firebase Spark)

## Fichiers
- `index.html` : site complet, interface de création et pages cadeaux.
- `firestore.rules` : règles de sécurité.
- `firebase.json` : configuration Firebase CLI.

## 1. Activer les services Firebase
Dans https://console.firebase.google.com/ , ouvre le projet `cadeau-db390`.

### Authentication
- Ouvre Authentication > Sign-in method.
- Active **Anonymous / Anonyme**.
- Enregistre.

### Firestore
- Ouvre Firestore Database.
- Crée la base de données si elle n'existe pas.
- Ouvre l'onglet Rules et remplace les règles par le contenu de `firestore.rules`.
- Publie les règles.

## 2. Déployer sur GitHub Pages
- Mets `index.html` à la racine du dépôt GitHub.
- Active GitHub Pages dans Settings > Pages.
- Ouvre le lien de ton site.

## 3. Utilisation
- Sans paramètre dans l'URL : l'éditeur s'ouvre directement.
- Prépare les cadeaux et clique sur « Terminer le site ».
- Copie le lien cadeau et envoie-le à ton parent.
- Garde le lien de départ pour modifier la page.

## Important : limite de l'administration sans serveur payant
Firebase Anonymous Auth donne une identité au navigateur, sans formulaire ni compte visible.
Le lien d'administration fonctionne sur le navigateur/appareil qui a créé la page, tant que les données du navigateur ne sont pas effacées et que la session anonyme est conservée.
Le lien cadeau fonctionne sur les autres appareils et ne montre pas l'administration.
Si tu effaces les données du navigateur ou changes d'appareil, l'identité anonyme peut être perdue et tu risques de ne plus pouvoir modifier la page.

## Gratuité et sécurité
- Cette version n'utilise ni Cloud Functions ni serveur payant.
- Le plan Spark comprend des quotas gratuits, mais il existe des limites d'utilisation. Vérifie les quotas affichés dans Firebase.
- Les pages sont lisibles par toute personne qui possède le lien. Ne mets pas de données personnelles sensibles.
- Les règles autorisent les lectures publiques nécessaires au lien cadeau, mais seules les écritures du propriétaire anonyme sont acceptées.
- Ne publie jamais de règles `allow read, write: if true`.
