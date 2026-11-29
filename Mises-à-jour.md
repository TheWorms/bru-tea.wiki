# <img src="https://github.com/TheWorms/bru-tea/raw/main/docs/icones/synchro.png" width="30" alt=""> Mises à jour

<img src="https://github.com/TheWorms/bru-tea/raw/main/docs/captures/accueil-mise-a-jour.jpg" width="340" align="right" alt="Le bouton Mise à jour sous le nom de la machine">

L'app cherche une nouvelle version à chaque ouverture (sur les [versions publiées](https://github.com/TheWorms/bru-tea/releases)).
Quand il y en a une, un bouton **Mise à jour x.y.z** apparaît sous le nom de la machine, sur l'accueil.

1. Touche-le : l'app télécharge la version et **vérifie son empreinte** (le fichier `.sha256` publié avec elle). Un
   fichier différent est écarté.
2. La première fois, Android demande d'autoriser Infusion à installer des applis, puis de confirmer.
3. Les fois suivantes, la mise à jour s'installe **sans confirmation**.

Pendant une infusion, l'installation attend qu'elle soit finie.

<br clear="right">

Ce qui change à chaque version : [Journal des versions](Journal-des-versions).

Le firmware de la machine, lui, ne se met jamais à jour par Infusion : passe par l'app officielle de BRU.
