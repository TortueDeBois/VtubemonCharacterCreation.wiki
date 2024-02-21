# VtubemonCharacterCreation

## Description

Ce projet permet aux viewers de créer un personnage pour le projet Vtubemon de Okplonk.
Il consiste en une page web où l'utilisateur peut choisir le physique de leur futur personnage.
Une seed pourra pourra être copié pour un google doc pour valider le personnage dans le projet avec d'autre information.
Ceux qui souhaite le partager, un bouton permet de télécharger une image.

## Sources des assets du projets

Les assets viennent d'un ensemble de tuiles créées par [LimeZu](https://limezu.itch.io/).

## Technologie utilisée

[Pyscript](https://pyscript.net/) permet l'utilisation de script python dans une page web.
Ce qui a permis de garder certaines logiques venant du premier prototype.

Dans les scripts python, les bibliothèques suivantes ont servi : 
* Js : permet la manipulation classique du DOM de javascript
* [Pillow](https://pillow.readthedocs.io/en/stable/) : permet la modification des images et l'ajout de métadata
* asyncio : permet la création et la gestion des tâches asynchrones