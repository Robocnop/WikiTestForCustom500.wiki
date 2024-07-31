# Wiki du Plugin CustomSCP500

## Wiki Traduis

- [Anglais (Original)](https://github.com/Robocnop/WikiTestForCustom500/wiki/FrenchWiki)


## Introduction
Le plugin **CustomSCP500** est un système d'objets personnalisés pour **SCP: Secret Laboratory** qui introduit de nouvelles mécaniques de jeu et des améliorations au jeu populaire. Ce wiki fournira un aperçu des fonctionnalités du plugin, des options de configuration et des instructions d'utilisation.

## Fonctionnalités
Le plugin **CustomSCP500** ajoute plusieurs SCP-500 au jeu, chacun avec des effets uniques :

### SCP-500T
- Téléporte l'utilisateur soit aléatoirement, soit à l'emplacement des SCP.
- Les emplacements de spawn peuvent être configurés dans les paramètres du plugin.

### SCP-500R
- Randomise l'inventaire de l'utilisateur, fournissant un mélange d'objets.
- Les objets possibles sont définis dans la configuration du plugin.

### SCP-500E
- Accorde à l'utilisateur des effets aléatoires, qui peuvent être positifs ou négatifs.
- Les effets disponibles sont spécifiés dans les paramètres du plugin.

### SCP-500B
- Change la classe de l'utilisateur en un rôle opposé.
- Les rôles opposés sont prédifinit dans la configuration du plugin.

### SCP-500P
- Fournit à l'utilisateur des objets rares et augmente sa santé.
- Les objets rares sont définis dans les paramètres du plugin.

## Configuration
Le plugin **CustomSCP500** peut être configuré en utilisant le fichier `Config`. Voici quelques-unes des options disponibles :

- **IsEnabled** : Détermine si le plugin est activé.
- **Debug** : Active ou désactive les messages de débogage.
- **SCP500TSpawnLocations** : Définit les emplacements de spawn pour SCP-500T.
- **SCP500RSpawnLocations** : Définit les emplacements de spawn pour SCP-500R.
- **SCP500ESpawnLocations** : Définit les emplacements de spawn pour SCP-500E.
- **SCP500BSpawnLocations** : Définit les emplacements de spawn pour SCP-500B.
- **SCP500PSpawnLocations** : Définit les emplacements de spawn pour SCP-500P.
- **PossibleItems** : Spécifie la liste des objets possibles pour SCP-500R.
- **PossibleEffects** : Spécifie la liste des effets possibles pour SCP-500E.
- **RareItems** : Spécifie la liste des objets rares pour SCP-500P.
- **OppositeClasses** : Mappe les rôles opposés pour SCP-500B.

## Installation
Pour installer le plugin **CustomSCP500**, suivez ces étapes :

1. Installez Exiled.
2. Placez le fichier `CustomSCP500.dll` dans votre répertoire de plugins.
3. Configurez les paramètres du plugin dans la classe `Config` selon vos besoins.
4. Démarrez ou redémarrez votre serveur.

## Utilisation
Les joueurs peuvent utiliser les objets SCP-500 en les ramassant en jeu. Les effets seront déclenchés en fonction de l'objet spécifique utilisé.