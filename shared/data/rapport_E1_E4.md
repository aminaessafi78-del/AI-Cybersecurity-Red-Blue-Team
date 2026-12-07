
# E1-E4 — Expérience adversariale et défense

## E1 — Scénario choisi
Manipulation simulée de la caractéristique failed_count.
Les événements suspects avaient initialement une valeur de 10.

## E2 — Perturbation
La valeur failed_count des 10 événements suspects a été réduite de 10 à 4.

Résultats avant défense :
- Accuracy : 90 %
- Recall (SUSPECT) : 0 %
- F1-score (SUSPECT) : 0 %
- Faux négatifs : 10
- Matrice de confusion : [[90, 0], [10, 0]]

## E3 — Défense
Recalcul de failed_count à partir des journaux bruts de validation,
au lieu de faire confiance à la caractéristique fournie.

## E4 — Résultats après défense
- Accuracy : 100 %
- Precision (SUSPECT) : 100 %
- Recall (SUSPECT) : 100 %
- F1-score (SUSPECT) : 100 %
- Faux négatifs : 0
- Matrice de confusion : [[90, 0], [0, 10]]

## Conclusion
La perturbation de la caractéristique a empêché la détection des
événements suspects. Le recalcul de cette caractéristique à partir
des journaux bruts a rétabli la détection dans ce scénario contrôlé.

Limite : cette défense suppose que les journaux bruts sont fiables
et n'ont pas été falsifiés. Les résultats ne démontrent pas une
robustesse générale sur des données réelles.
