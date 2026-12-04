# 🔗 Graphes de Markov – Analyse et visualisation en C

Programme en **C** qui analyse une **chaîne de Markov** à partir d'un fichier texte : vérification, décomposition en classes avec l'**algorithme de Tarjan**, **diagramme de Hasse**, **matrice de transition**, **distributions stationnaires** et **périodes**. Les graphes sont exportés au format **Mermaid** pour être visualisés.

Projet de mathématiques et d'informatique (TI301) réalisé en équipe à l'**EFREI Paris** (novembre 2025).

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white) ![Mermaid](https://img.shields.io/badge/Export-Mermaid-ff3670)

## Fonctionnalités

Le programme propose un menu interactif :

1. **Vérification de Markov** : la somme des probabilités sortantes de chaque sommet vaut 1
2. **Export Mermaid** du graphe, à afficher sur GitHub ou sur [mermaid.live](https://mermaid.live)
3. **Algorithme de Tarjan** : composantes fortement connexes (classes)
4. **Diagramme de Hasse** des classes, sans liens transitifs
5. **Caractéristiques du graphe** : classes transitoires et persistantes, états absorbants, irréductibilité
6. **Matrice de transition** et ses puissances
7. **Distribution stationnaire** par classe, par convergence des puissances de matrice
8. **Période** de chaque classe (classe apériodique ou non)
9. **Tout exécuter** d'un coup

## Exemple

Avec le fichier fourni `exemple1.txt` :

```text
--- ALGORITHME DE TARJAN ---
C1 : 2 4 3 1
IRREDUCTIBILITE :
  [OK] Le graphe est IRREDUCTIBLE (une seule classe)
[OK] Distribution stationnaire (convergence a k=29)
Classe C1 : Periode = 1 -> Classe aperiodique
```

## Format du fichier d'entrée

```text
4          ← nombre de sommets
1 1 0.95   ← sommet de départ, sommet d'arrivée, probabilité
1 2 0.04
1 3 0.01
...
```

## Structure du code

| Fichier | Rôle |
|---|---|
| `main.c` | Menu et enchaînement des analyses |
| `liste_adjacence.c/.h` | Lecture du graphe, liste d'adjacence, vérification, export Mermaid |
| `stack.c/.h` | Pile utilisée par Tarjan |
| `tarjan.c/.h` | Algorithme de Tarjan et partition en classes |
| `hasse.c/.h` | Liens entre classes et diagramme de Hasse |
| `matrix.c/.h` | Matrices, puissances, distributions stationnaires, périodes |

## Compilation et lancement

```bash
cmake -B build
cmake --build build
./build/markov        # puis saisir : exemple1.txt
```

## Équipe

Projet réalisé en équipe. Dépôt d'origine : [AliRzM2030/Graphique-de-Markov](https://github.com/AliRzM2030/Graphique-de-Markov).
