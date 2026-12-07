
# Rapport A2 — Assistant intelligent Red Team

## 1. Objectif
Développer un assistant de décision capable de classifier les événements
de sécurité et de leur attribuer un niveau de priorité.

## 2. Architecture
L'assistant utilise un modèle Decision Tree entraîné sur des données
synthétiques de tentatives de connexion.

Il reçoit le nombre d'échecs de connexion observés dans une fenêtre
temporelle de 20 minutes.

## 3. Fonctionnement
- Événement normal : classification NORMAL, priorité LOW.
- Événement suspect : classification SUSPECT, priorité HIGH.

L'assistant utilise les prédictions du modèle pour produire une
classification et une explication simple.

## 4. Évaluation
Jeu de validation : 100 événements.
- Événements normaux : 90
- Événements suspects : 10

Résultats :
- Accuracy : 100 %
- Precision : 100 %
- Recall : 100 %
- F1-score : 100 %
- Faux positifs : 0
- Faux négatifs : 0

Matrice de confusion :
[[90, 0],
 [0, 10]]

## 5. Limites
Les données sont synthétiques et contrôlées.
Les résultats ne garantissent pas les mêmes performances sur des
données réelles.
Le système est un prototype d'aide à la décision basé sur un
Decision Tree, et non un assistant LLM autonome.
