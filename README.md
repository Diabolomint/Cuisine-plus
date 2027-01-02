<div align="center">

# À la louche

Le carnet de recettes de la maison, sur Android. Simple, épuré, et bientôt à partager entre proches.

<a href="https://github.com/Diabolomint/Cuisine-plus/raw/HEAD/telechargement/cuisine-plus.apk"><img src="docs/telecharger.svg" alt="Télécharger l'application" width="380"></a>

Version 0.7.1 · Android 9 ou plus · [Nouveautés](CHANGELOG.md) · [À venir](#à-venir)

<img src="docs/captures/accueil.png" alt="L'accueil et ses types de plat" width="130">
<img src="docs/captures/vignettes.png" alt="Les recettes en vignettes" width="130">
<img src="docs/captures/recette.png" alt="Une recette" width="130">
<img src="docs/captures/saisie.png" alt="La saisie d'une recette" width="130">
<img src="docs/captures/compte.png" alt="La connexion avec Google" width="130">
<img src="docs/captures/nuit.png" alt="L'accueil en mode nuit" width="130">

</div>

## Installer

1. Sur le téléphone, touche **Télécharger l'application**.
2. Ouvre le fichier `cuisine-plus.apk` et accepte l'installation hors Play Store.

Une nouvelle version s'installe par-dessus l'ancienne, y compris quand elle s'appelait encore **Cuisine+** : les recettes sont conservées.

> **Depuis une version 0.1 à 0.3**, il faut réinstaller une seule fois, car la clé de signature a changé : exporte ton carnet, désinstalle l'application, installe la dernière version, puis importe ton carnet.

## Ce qu'elle fait aujourd'hui

| Où | Ce que tu y trouves |
|---|---|
| **Accueil** | Le sommaire du carnet : une case numérotée par type de plat, et en haut trois icônes pour chercher, ajouter, exporter ou importer. |
| **Onglets** | Sur le bord droit, comme des intercalaires, pour passer d'un type de plat à l'autre. |
| **Vignettes** | Les recettes du type choisi, en petites vignettes avec la photo du plat, et une recherche par nom ou par ingrédient. |
| **Recette** | Des quantités recalculées selon le nombre de personnes, des ingrédients à barrer d'un toucher, un écran qui reste allumé. |
| **Saisie** | Du texte libre : un ingrédient par ligne, une étape par ligne. Une ligne qui finit par « : » devient un intertitre. |
| **Compte** | Facultatif : une connexion avec Google enregistre les recettes et leurs photos en ligne, pour les retrouver sur un autre téléphone. L'application reste utilisable sans Internet, et envoie les changements au retour du réseau. |
| **Export et import** | Tout le carnet, photos comprises, dans un seul fichier. |

Sans compte, les recettes restent sur le téléphone. Avec un compte, elles sont aussi gardées en ligne, dans une base hébergée à Paris où chacun n'accède qu'aux siennes. La connexion elle-même passe par les services de Google. « Mon compte » permet de tout effacer. Le détail est dans la [politique de confidentialité](https://diabolomint.github.io/Nero-apps/cuisine-plus/confidentialite/).

## Changer de téléphone

Avec un compte : ouvre le menu ⋮, touche **Se connecter avec Google**, puis fais de même sur le nouveau téléphone. Cette connexion est toute nouvelle : garde aussi un export de ton carnet.

Sans compte, avec un fichier :

1. Sur l'ancien téléphone, ouvre le menu ⋮, touche **Exporter le carnet** et choisis où ranger le fichier (Drive, carte SD, téléchargements…).
2. Sur le nouveau, touche **Importer un carnet** et choisis ce fichier.

L'import complète le carnet sans rien effacer. Si une recette existe des deux côtés, la version modifiée le plus récemment est gardée.

## À venir

Rien de ce qui suit n'est encore dans la version à télécharger.

### Cuisiner à plusieurs

- **Groupe de proches** : on le rejoint avec un code d'invitation. Les recettes et les photos restent entre ses membres.
- **Profils** : un écran d'accueil pour choisir qui cuisine, avec un nom et un avatar, sans limite de nombre. Le profil actif reste visible, et on en change d'un toucher.
- **Recettes signées** : chaque recette porte un ou plusieurs auteurs. On affiche les siennes, celles d'un proche ou celles de tout le groupe.
- **Galerie de photos** : sur chaque recette, chacun ajoute la photo de sa version, avec une légende s'il le souhaite. Les photos s'ouvrent en plein écran, avec leur auteur et leur date.

### Et aussi

Une sortie sur le Play Store.

## Crédits

Polices Bitter et Instrument Sans, sous licence OFL (dossier [`licences/`](licences)). Photo des captures : Rachel Michetti, CC0.
