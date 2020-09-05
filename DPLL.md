## Organisation du code

Pour rendre le code plus modulaire et souple, ainsi que pour simplifier l'écriture et les tests, l'algorithme DPLL est découpé en sous-problèmes. Chaque sous-problème correspond à une étape de l'algorithme et donne lieu à une fonction agissant sur un ensemble de clauses. On notera les fonction suivantes :

* red
* li
* ru
* assign
* dpll
* algo_dpll

Pour récupérer un éventuel modèle de la formule, il est nécessaire de sauvegarder les affectations choisies pour certaines variables, et permettant la réduction. Ces affectations surviennent dans deux cas de réduction :

### Suppression des clauses contenant des littéraux isolés

Lorsqu'une clause contient un (ou des) littéral (littéraux) isolés, on peut réduire l'ensemble de clauses en considérant que ce littéral vaut Vrai. Les clauses concernées deviennent donc valides et ne sont plus utiles, elles peuvent être supprimées. Cette action supprime donc toutes les occurrences de la variable, et il faut donc sauvegarder la valeur choisie (toujours Vrai).

#### Exemple

* `x1` + `x2` + `x3`
* `-x2` + `-x3`
* `x1` + `x3`

devient :

* `-x2` + `-x3`

en considérant que `x1` vaut Vrai. Car la première et la dernière clause deviennent valides.

### Affectation d'une valeur à une variable

Un des mécanismes principaux de DPLL est de faire une réduction en choisissant explicitement une valeur pour une variable donnée, lorsque toutes les autres réductions ne modifient plus l'ensemble de clauses. On a alors deux cas de figure :

__xi = 1__

Dans ce cas, toutes les clauses contenant xi deviennent valides et donc peuvent être supprimées. Les clauses contenant `-xi` peuvent être amputées de ce littéral.
* `xa` + `-xi` + `xb` devient
* `xa` + `xb`

__xi = 0__

Ce cas est exactement l'inverse, donc on supprime les clauses contenant `-xi` et on ampute `xi` aux clauses le contenant.

Dans tous les cas, la variable assignée n'a plus d'occurrence dans la réduction effectuée. Nous devons donc conserver la valeur de l'assignation. Nous avons fait le choix de simplifier le programme en ne conservant cette valeur que si l'appel à DPLL avec la réduction a été fructueux.


### Structure d'assignation

La structure utilisée pour stocker les valeurs choisies pour chaque variable est un simple tableau qu'il conviendra d'initialiser en conséquence de la taille de l'ensemble de clauses : 

```
typedef struct{
  int taille;
  int[] val;
}Assign;
```

## Description des fonctions

Pour simplifier la manipulation des ensembles de clauses, on utilise la représentation en liste doublement chaînée proposée dans la lib (`logique.h`).

```
typedef struct _Lstc{
  Clause c;
  struct _Lstc* nxt;
  struct _Lstc* prv;
}Fnc_l;
```

### red

```
int red(Fnc_l** lst);
```

Réduit l'ensemble de clauses pointé par lst et retourne Vrai ssi cet ensemble a été modifié.

### li

```
int li(Fnc_l** lst, Assign* a);
```

Supprime les clauses de *lst qui contiennent des littéraux isolés. L'assignation est mise à jour en cas de besoin. Retourne Vrai ssi l'ensemble a été modifié.

### ru

```
int ru(Fnc_l** lst);
```

Applique la réduction unitaire à l'ensemble pointé par lst. Retourne Vrai ssi l'ensemble a été modifié.

### assign

```
Fnc_l* assign(Fnc_l* lst, int var, int val);
```

Retourne une nouvelle liste, dans laquelle on a modifié les clauses en fonction de la valeur `val` qu'on associe à la variable `var` :

* les clauses contenant désormais 1 sont supprimées.
* les 0 sont supprimés des clauses

La liste retournée est une copie. La liste originale n'est pas modifiée.

### dpll

```
int dpll(Fnc f, Assign* a);
```

Fonction d'amorce de DPLL. L'assignation contient la trace de l'algorithme à la fin de l'exécution.

### algo_dpll

```
int algo_dpll(Fnc_l* lst, Assign* a);
```

Fonction récursive appliquant DPLL. Retourne Vrai ssi l'ensemble de clauses est sat.

