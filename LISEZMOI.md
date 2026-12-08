# À table !

Application de menus illustrés avec lecture audio, pour les résidents du Centre d'Habitat de Sornac.

## Mettre en ligne (une seule fois, environ 5 minutes)

1. Créez un compte gratuit sur github.com, puis un nouveau dépôt nommé `a-table` (public).
2. Dans le dépôt : « Add file » puis « Upload files ». Glissez `index.html`, `menus.json` et `.nojekyll`, puis « Commit changes ».
3. Allez dans « Settings » puis « Pages ». Source : « Deploy from a branch ». Branche : `main`, dossier `/ (root)`. Enregistrez.
4. Après une ou deux minutes, le lien apparaît en haut de la page : `https://VOTRE-NOM.github.io/a-table/`. Ce lien s'ouvre sur tous les téléphones et tablettes.
5. Sur un téléphone : menu du navigateur, puis « Ajouter à l'écran d'accueil ». L'application a alors son icône.

## Mettre à jour les menus chaque semaine

1. Ouvrez le lien sur une tablette, puis « Espace équipe » (code 1234 au départ, à changer).
2. Saisissez les menus et les photos des plats, puis enregistrez.
3. Dans « Réglages et sauvegarde » : « Préparer la sauvegarde » puis « Copier ».
4. Sur GitHub, ouvrez `menus.json`, cliquez sur le crayon, remplacez tout le contenu par le texte copié, puis « Commit changes ».
5. Quelques instants plus tard, tous les appareils affichent les nouveaux menus.

Les photos sont comprises dans le texte copié, réduites automatiquement pour rester légères. Une photo sert pour un plat d'un jour précis.

## Ajouter de vraies photos des plats (méthode simple)

L'application cherche toute seule une photo dans le dossier `photos` pour chaque plat. Si elle n'en trouve pas, elle affiche l'image automatique.

1. Prenez le plat en photo (ou utilisez une photo libre de droits : Wikimedia Commons, Pexels, Unsplash).
2. Nommez le fichier d'après le plat, en minuscules, sans accents, avec des tirets, et terminez par `.jpg`.
   Exemples : `steak-hache.jpg`, `haricots-beurre-persilles.jpg`, `liegeois-vanille.jpg`, `salade-de-lentilles-vinaigrette.jpg`.
3. Sur GitHub : « Add file » → « Upload files », glissez les photos dans le dossier `photos` (écrivez `photos/` devant le nom la première fois pour créer le dossier), puis « Commit changes ».
4. Dès que le plat apparaît dans un menu, sa photo s'affiche sur tous les appareils.

Conseil : une photo de moins de 300 Ko suffit, l'affichage est en petit format. Une même photo sert chaque fois que le plat revient.
