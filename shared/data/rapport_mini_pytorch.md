
# Mini-exemple Red Team — PyTorch

## Objectif
Développer un réseau de neurones léger pour classifier
les événements réseau normaux et suspects du scénario A2.

## Framework
PyTorch 2.14.1 (CPU).

## Architecture
- Entrée : 3 caractéristiques réseau
- Couche cachée : 16 neurones
- Couche cachée : 8 neurones
- Sortie : 1 neurone
- Activations : ReLU
- Optimiseur : Adam
- Fonction de perte : BCEWithLogitsLoss
- Entraînement : 50 époques

## Données
- Total : 200 événements synthétiques
- Entraînement : 160 événements
- Test : 40 événements
- Caractéristiques : bytes_transferred,
  packet_count, duration_seconds

## Résultats sur le test
- Accuracy : 100 %
- Precision : 100 %
- Recall : 100 %
- F1-score : 100 %
- Matrice de confusion : [[38, 0], [0, 2]]

## Limites
Le jeu de test contient seulement 2 événements suspects.
Les données sont synthétiques et contrôlées.
Ces résultats ne garantissent pas les mêmes performances
sur du trafic réseau réel.

## Conclusion
Ce mini-exemple démontre l'utilisation de PyTorch
pour entraîner et évaluer un modèle MLP de classification
dans un environnement de laboratoire.
