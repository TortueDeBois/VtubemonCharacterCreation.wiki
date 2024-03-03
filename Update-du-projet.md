# Description

Nous retrouverons ici les éléments mis en place pour apporter des modifications aux projets.
Plusieurs scénarios sont décrit ici.

## Scénario 1 : Ajout de sprites

1. Ajouter les sprites dans le dossier du type de contenu (body pour les corps, hair pour les cheveux, ...).
2. Utiliser l'outil "data_lister.py" et remplacer le tableau data dans "main.py"
3. Push le changement, les images seront accessible lors que la fin du déploiement.

## Scénario 2 : Ajout d'un nouveau type de composants

1. Si le dossier n'existe pas encore dans assets, créez en un et placer-y un les sprites voulus.
2. Comme dans le scénario 1, modifier data dans "main.py"
3. Ajouter dans le tableau order le nom du composant (avec le même nom que le dossier).
/!\ l'ordre dans order à son importance
4. Ajouter les buttons pour permettre la sélection par les utilisateurs

Voici le block à copier : 
```
<div class="row">
    <h2>Hair</h2>
</div>
<div class="row space">
    <button class="arrow hair" py-click="minus">
        <img class="arrow reverse hair" src="https://github.com/TortueDeBois/HelloGitPage/blob/main/assets/static/arrow.png?raw=true">
    </button>
    <p class="name index hair">-1</p>
    <button class="arrow hair" py-click="plus">
        <img class="arrow hair" src="https://github.com/TortueDeBois/HelloGitPage/blob/main/assets/static/arrow.png?raw=true">
    </button>
</div>
```
A adapter : 
* le titre dans la balise **h2**
* tous les **hair** dans les classes par le noms du nouveaux composants (toujours le même que le nom du dossier)