## Introduction

Le programme de modélisation logique d'un plateau dans un fichier DIMACS se base sur les 5 cas possibles de valeur pour une case. Pour chaque valeur (0, 1, 2, 3, 4) un fichier DIMACS CNF décrit le problème. Ce fichier est `/bin/src/caseX.sat` où X est la valeur de la case.

La conjonction de toutes les cases d'un plateau nous donne alors une conjonction de formes normales conjonctives : c'est alors aussi une forme normale conjonctive.

## Description des cinq cas

La description d'une case particulière se fait en suivant la convention de notation suivante : `x1`, `x2`, `x3`, et `x4` sont les variables booléennes représentant les pixels de la case telle que l'on ai :

    x1     x2
      O---O
      | X |
      O---O
    x4     x3

Une modélisation logique triviale est de considérer tous les cas possibles d'assignation. Par exemple pour une valeur 1, on a les possibilités suivantes pour satisfaire le plateau uni-case : 

* `x1` et `-x2` et `-x3` et `-x4`
* `-x1` et `x2` et `-x3` et `-x4`
* `-x1` et `-x2` et `x3` et `-x4`
* `-x1` et `-x2` et `-x3` et `x4`

En faisant la disjonction de tous ces cas, nous obtenons une forme normale disjonctive décrivant la case. La transformation en forme normale conjonctive a été faite à la main et vérifiée à l'aide de l'outil BDDC.

### Case de valeur 0

L'ensemble de clause correspondant à la valeur 0 est trivialement :

* `-x1`
* `-x2`
* `-x3`
* `-x4`

Le fichier DIMACS correspondant est donc :

    c Description en CNF d'une case de valeur 0
    p cnf 4 4 -1 0 -2 0 -3 0 -4 0


### Case de valeur 1

L'ensemble de clauses correspondant à une case de valeur 1 est :

* `-x1` + `-x2`
* `-x1` + `-x3`
* `-x1` + `-x4`
* `-x2` + `-x3`
* `-x2` + `-x4`
* `-x3` + `-x4`
* `x1` + `x2` + `x3` + `x4`

(Les fichiers DIMACS ne sont plus donnés à partir d'ici pour plus de lisibilité. Se référer aux sources : `/bin/src/caseX.sat`)

### Case de valeur 2

L'ensemble de clause correspondant est :

* `x1` + `x3`
* `-x1` + `-x3`
* `x2` + `x4`
* `-x2` + `-x4`


### Case de valeur 3

Par opposition à une case de valeur 1 (ce qui correspond à 3 pixels blancs) on obtient :

* `x1` + èx2`
* `x1` + `x3`
* `x1` + `x4`
* `x2` + `x3`
* `x2` + `x4`
* `x3` + `x4`
* `-x1` + `-x2` + `-x3` + `-x4`


### Case de valeur 4

Par opposition à une case de valeur 0, et trivialement on obtient :

* x1
* x2
* x3
* x4

## Conjonction des cases du plateau

Le programme réalise la conversion de chaque case du plateau en forme normale conjonctive grâce aux fichiers DIMACS décris plus haut. Il remplace ensuite les indices des variables en fonction de l'emplacement de la case. En effet, en connaissant les coordonnées de la case actuellement modélisée ainsi que la taille du plateau, on peut calculer assez facilement le numéro correspondant à chaque variable. Le programme réalise ainsi la conjonction de toutes les formes normales conjonctives associées à chaque case, puis crée un fichier DIMACS CNF pour l'y stocker.


## Exemple sur un plateau de taille 3

Prenons le plateau aléatoirement généré suivant :

    O---O---O---O
    | 4 | 2 | 1 |
    O---O---O---O
    | 3 | 2 | 0 |
    O---O---O---O
    | 1 | 1 | 1 |
    O---O---O---O

La première case nous donnera la forme normale conjonctive suivante :

* `x1`
* `x1`
* `x5`
* `x6`

La deuxième nous donnera :

* `x2` + `x7`
* `-x2` + `-x7`
* `x3` + `x6`
* `-x3` + `-x6`

Et au final, en faisant la conjonction des neuf cases du plateau, on obtient le fichier DIMACS suivant (les commentaires ont été rajoutés pour plus de lisibilité) : 

    c Fichier CNF généré automatiquement
    p cnf 16 51
    c ----------- case 1 ------------
    1 0
    2 0
    6 0
    5 0
    c ----------case 2 -------------
    2 7 0
    -2 -7 0
    3 7 0
    -3 -7 0
    c ---------- case 3 -------------
    -3 -4 0
    -3 -8 0
    -3 -7 0
    -4 -8 0
    -4 -7 0
    -8 -7 0
    3 4 8 7 0
    c ---------- case 4 -------------
    -5 -6 -10 -9 0
    5 6 0
    5 10 0
    5 9 0
    6 10 0
    6 9 0
    10 9 0
    c ---------- case 5 -------------
    6 11 0
    -6 -11 0
    7 10 0
    -7 -10 0
    c ---------- case 6 -------------
    -7 0
    -8 0
    -12 0
    -11 0
    c ---------- case 7 -------------
    -9 -10 0
    -9 -14 0
    -9 -13 0
    -10 -14 0
    -10 -13 0
    -14 -13 0
    9 10 14 13 0
    c ---------- case 8 -------------
    -10 -11 0
    -10 -15 0
    -10 -14 0
    -11 -15 0
    -11 -14 0
    -15 -14 0
    10 11 15 14 0
    c ---------- case 9 -------------
    -11 -12 0
    -11 -16 0
    -11 -15 0
    -12 -16 0
    -12 -15 0
    -16 -15 0
    11 12 16 15 0
