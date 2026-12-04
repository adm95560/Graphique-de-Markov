# 🔗 Graphes de Markov – Analyse et visualisation en C

Programme en **C** qui lit un graphe pondéré par des probabilités, vérifie qu'il s'agit bien d'une **chaîne de Markov**, identifie ses **classes** avec l'**algorithme de Tarjan** et génère son **diagramme de Hasse**, exporté au format **Mermaid** pour la visualisation.

Projet de mathématiques et d'informatique réalisé en équipe à l'**EFREI Paris** (novembre 2025).

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white) ![Mermaid](https://img.shields.io/badge/Export-Mermaid-ff3670)

## Fonctionnalités

- **Lecture d'un graphe** depuis un fichier texte et stockage en **liste d'adjacence**
- **Vérification de Markov** : la somme des probabilités sortantes de chaque sommet doit valoir 1
- **Export Mermaid** du graphe, pour l'afficher dans GitHub ou sur [mermaid.live](https://mermaid.live)
- **Algorithme de Tarjan** : décomposition du graphe en composantes fortement connexes (classes)
- **Diagramme de Hasse** : liens entre classes, suppression des liens transitifs, export Mermaid
- **Calcul matriciel** (en cours) : matrice de transition, puissances de matrice, convergence

## Structure du code

| Fichier | Rôle |
|---|---|
| `main.c` | Point d'entrée et enchaînement des étapes |
| `liste_adjacence.c/.h` | Lecture du graphe, liste d'adjacence, vérification de Markov, export Mermaid |
| `stack.c/.h` | Pile utilisée par Tarjan |
| `tarjan.c/.h` | Algorithme de Tarjan et partition en classes |
| `hasse.c/.h` | Liens entre classes et diagramme de Hasse |
| `matrix.c/.h` | Opérations sur les matrices de transition |

## Format du fichier d'entrée

```text
4          ← nombre de sommets
1 1 0.5    ← sommet de départ, sommet d'arrivée, probabilité
1 2 0.5
2 3 1.0
...
```

## Compilation

```bash
cmake -B build
cmake --build build
./build/markov
```

> ⚠️ La partie 3 (calcul matriciel) est en cours de développement : certaines fonctions restent à implémenter.

## Équipe

Projet réalisé en équipe. Dépôt d'origine : [AliRzM2030/Graphique-de-Markov](https://github.com/AliRzM2030/Graphique-de-Markov).
