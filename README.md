# Atelier Brise-Mèche
<img width="737" height="444" alt="image" src="https://github.com/user-attachments/assets/ada8803f-a171-4151-b5c0-3c609298ec51" />

Site web d’un salon de coiffure fictif à Montréal, fait en HTML, CSS et JavaScript dans un seul fichier.

## Contenu

- **Accueil** : présentation et état du salon (ouvert ou fermé, à l’heure de Montréal)
- **Services** : liste des services et des prix
- **Heures et adresse** : horaire de la semaine et carte Google Maps de Montréal
- **Nous contacter** : formulaire, téléphone et courriel

Le site s’adapte au mobile et au mode sombre. Les ciseaux s’animent au survol et les sections apparaissent en fondu. Les animations sont désactivées si l’appareil demande de réduire les mouvements.

## Lancer le site

Aucune installation ni compilation. Ouvrez `index.html` dans un navigateur. Une connexion Internet est nécessaire pour la carte et les polices.

## Mettre en ligne avec GitHub Pages

1. Ajoutez `index.html` et `README.md` à la racine du dépôt.
2. Allez dans **Settings > Pages**.
3. Sous **Build and deployment**, choisissez **Deploy from a branch**.
4. Sélectionnez la branche `main`, le dossier `/ (root)`, puis **Save**.

## À savoir

- Le salon, l’adresse, le téléphone, le courriel, les prix et les heures sont fictifs.
- Le formulaire est une démonstration : aucun message n’est envoyé.
- Les heures se modifient dans la constante `h` du script.
- La carte utilise une adresse d’intégration sans clé API.
