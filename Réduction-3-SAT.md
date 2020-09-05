## Réduction 3-SAT

Une réduction du problème en un problème 3-SAT a été implémentée. Elle se base sur l'algorithme donné en cours. L'intérêt n'est pas immense dans le cas de la représentation du squaro car les clauses déjà établies par la méthode utilisée par le programme de modélisation ont au plus quatre littéraux. La majorité en ont deux ou trois. La réduction en 3-sat n'est donc plus vraiment une réduction : on ajoute des clauses et des littéraux supplémentaires pour ne réduire la taille des clauses les plus grosses (qui sont très peu nombreuses) d'un seul littéral.

Le programme prend donc en paramètre un fichier DIMACS CNF listant un certain nombre de clauses, et crée un fichier DIMACS CNF équivalent mais chaque clause est composé de 3 littéraux.

## Exemple

Pour le plateau de taille 3 suivant :

    O---O---O---O
    | 1 | 3 | 3 |
    O---O---O---O
    | 1 | 3 | 3 |
    O---O---O---O
    | 0 | 2 | 2 |
    0---0---0---O

On obtient la représentation en DIMACS suivante :

    c Fichier CNF généré automatiquement
    p cnf 16 62
    -1 -2 0
    -1 -6 0
    -1 -5 0
    -2 -6 0
    -2 -5 0
    -6 -5 0
    1 2 6 5 0
    -2 -3 -7 -6 0
    2 3 0
    2 7 0
    2 6 0
    3 7 0
    3 6 0
    7 6 0
    -3 -4 -8 -7 0
    3 4 0
    3 8 0
    3 7 0
    4 8 0
    4 7 0
    8 7 0
    -5 -6 0
    -5 -10 0
    -5 -9 0
    -6 -10 0
    -6 -9 0
    -10 -9 0
    5 6 10 9 0
    -6 -7 -11 -10 0
    6 7 0
    6 11 0
    6 10 0
    7 11 0
    7 10 0
    11 10 0
    -7 -8 -12 -11 0
    7 8 0
    7 12 0
    7 11 0
    8 12 0
    8 11 0
    12 11 0
    -9 0
    -10 0
    -14 0
    -13 0
    -10 -11 -15 0
    -10 -11 -14 0
    -10 -15 -14 0
    10 11 15 0
    10 11 14 0
    10 15 14 0
    11 15 14 0
    -15 -14 -11 0
    -11 -12 -16 0
    -11 -12 -15 0
    -11 -16 -15 0
    11 12 16 0
    11 12 15 0
    11 16 15 0
    12 16 15 0
    -16 -15 -12 0

La réduction 3-SAT donne :

    c Fichier CNF généré automatiquement
    p cnf 66 115
    -1 -2 17 0
    -1 -2 -17 0
    -1 -6 18 0
    -1 -6 -18 0
    -1 -5 19 0
    -1 -5 -19 0
    -2 -6 20 0
    -2 -6 -20 0
    -2 -5 21 0
    -2 -5 -21 0
    -6 -5 22 0
    -6 -5 -22 0
    1 2 23 0
    -23 6 5 0
    -2 -3 24 0
    -24 -7 -6 0
    2 3 25 0
    2 3 -25 0
    2 7 26 0
    2 7 -26 0
    2 6 27 0
    2 6 -27 0
    3 7 28 0
    3 7 -28 0
    3 6 29 0
    3 6 -29 0
    7 6 30 0
    7 6 -30 0
    -3 -4 31 0
    -31 -8 -7 0
    3 4 32 0
    3 4 -32 0
    3 8 33 0
    3 8 -33 0
    3 7 34 0
    3 7 -34 0
    4 8 35 0
    4 8 -35 0
    4 7 36 0
    4 7 -36 0
    8 7 37 0
    8 7 -37 0
    -5 -6 38 0
    -5 -6 -38 0
    -5 -10 39 0
    -5 -10 -39 0
    -5 -9 40 0
    -5 -9 -40 0
    -6 -10 41 0
    -6 -10 -41 0
    -6 -9 42 0
    -6 -9 -42 0
    -10 -9 43 0
    -10 -9 -43 0
    5 6 44 0
    -44 10 9 0
    -6 -7 45 0
    -45 -11 -10 0
    6 7 46 0
    6 7 -46 0
    6 11 47 0
    6 11 -47 0
    6 10 48 0
    6 10 -48 0
    7 11 49 0
    7 11 -49 0
    7 10 50 0
    7 10 -50 0
    11 10 51 0
    11 10 -51 0
    -7 -8 52 0
    -52 -12 -11 0
    7 8 53 0
    7 8 -53 0
    7 12 54 0
    7 12 -54 0
    7 11 55 0
    7 11 -55 0
    8 12 56 0
    8 12 -56 0
    8 11 57 0
    8 11 -57 0
    12 11 58 0
    12 11 -58 0
    -9 59 60 0
    -9 59 -60 0
    -9 -59 60 0
    -9 -59 -60 0
    -10 61 62 0
    -10 61 -62 0
    -10 -61 62 0
    -10 -61 -62 0
    -14 63 64 0
    -14 63 -64 0
    -14 -63 64 0
    -14 -63 -64 0
    -13 65 66 0
    -13 65 -66 0
    -13 -65 66 0
    -13 -65 -66 0
    -10 -11 -15 0
    -10 -11 -14 0
    -10 -15 -14 0
    10 11 15 0
    10 11 14 0
    10 15 14 0
    11 15 14 0
    -15 -14 -11 0
    -11 -12 -16 0
    -11 -12 -15 0
    -11 -16 -15 0
    11 12 16 0
    11 12 15 0
    11 16 15 0
    12 16 15 0
