# Qui, moi ?

Jeu de soirée de 3 à 10 joueurs : « qui est le plus susceptible » avec des cartes à compléter. Chacun joue sur son téléphone.

## Mettre en ligne avec GitHub Pages

1. Sur github.com, crée un nouveau dépôt **public** nommé `qui-moi`.
2. Clique sur **Add file > Upload files**, dépose tous les fichiers de ce dossier (pas le .zip), puis **Commit changes**.
3. Va dans **Settings > Pages**.
4. Dans **Build and deployment**, mets **Source** sur **Deploy from a branch**.
5. Choisis la branche **main** et le dossier **/ (root)**, puis **Save**.
6. Patiente quelques minutes. L'adresse sera `https://TON-PSEUDO.github.io/qui-moi/`.

## Jouer à plusieurs

1. Ouvre l'adresse, touche **Créer une partie**.
2. Envoie le lien, montre le QR code ou donne le code à 5 caractères.
3. Les autres entrent leur prénom. Dès 3 joueurs, lance la partie.

Garde le jeu ouvert et l'écran allumé sur le téléphone qui a créé la partie.

Pour l'avoir comme une appli : sur iPhone, Safari > Partager > Sur l'écran d'accueil. Sur Android, Chrome > menu > Ajouter à l'écran d'accueil.

## Bon à savoir

- Les téléphones communiquent par un relais public gratuit (EMQX ou HiveMQ), sans garantie de service. N'y écris rien de privé.
- Le dépôt et le site sont publics : tout le monde peut y voir les cartes.
- Les polices et deux petites bibliothèques sont chargées depuis internet.
