# Calculateur de moyenne et mention (AlgoBox)

## Contexte
Mini-projet de TP guidé réalisé pour pratiquer la gestion de version avec Git et GitHub sur un algorithme simple.

## Objectifs
- Lire un nombre `n` de notes et calculer leur moyenne.
- Déterminer automatiquement la mention associée.
- Tracer l'évolution du projet via plusieurs commits et un tag/release figé.

## Fonctionnalités réalisées
- Saisie de `n` notes via une boucle `POUR`.
- Calcul de la somme et de la moyenne.
- Attribution de la mention (`Très bien`, `Bien`, `Assez bien`, `Passable`, `Insuffisant`).

## Technologies utilisées
- AlgoBox (`src/programme.algo`)
- Git & GitHub
## Utilisation
Ouvrir `src/programme.algo` dans AlgoBox, lancer l'exécution, saisir `n` puis les `n` notes.
## Jeux de tests
- `n = 3`, notes `12`, `14`, `16` -> moyenne `14`, mention `Bien`.
- ## Limites
- Pas de protection explicite contre `n = 0` (division par zéro) ni contre les notes hors `[0, 20]`.

## Limites
- Pas de protection contre `n = 0` (division par zéro) ni contre les notes hors `[0, 20]`.

## Auteur
Miguel OGOUSSAN — EPF Troyes (TP Guidé).
