
# A3 — Documentation des scénarios Red Team

## 1. Scénario A1 — Tentatives de connexion échouées

### Objectif
Simuler une série de tentatives de connexion échouées
afin d'évaluer la capacité du système à détecter une activité suspecte.

### Hypothèse
Une concentration de plusieurs échecs de connexion provenant
d'une même adresse IP dans une fenêtre de 20 minutes
peut indiquer une activité anormale.

### Données
- Fichier : red_team_scenario1_failed_logins.csv
- Nombre d'événements : 200
- Événements normaux : 190
- Événements suspects : 10
- Colonnes : timestamp, source_ip, username, event_type,
  status, scenario_id, label

### Résultat attendu
Identifier les événements suspects à partir du nombre
de connexions échouées dans une fenêtre temporelle.

### Limites
Scénario synthétique et contrôlé. Les résultats ne représentent
pas nécessairement le comportement d'un réseau réel.

---

## 2. Scénario A2 — Anomalies de trafic réseau

### Objectif
Simuler un trafic réseau contenant des événements normaux
et des événements présentant des caractéristiques inhabituelles.

### Hypothèse
Des volumes de données, nombres de paquets ou durées
inhabituels peuvent signaler une anomalie réseau.

### Données
- Fichier : red_team_scenario2_network_traffic.csv
- Nombre d'événements : 200
- Événements normaux : 190
- Événements suspects : 10
- Colonnes : timestamp, source_ip, destination_ip, protocol,
  bytes_transferred, packet_count, duration_seconds,
  scenario_id, label

### Résultat attendu
Identifier les événements suspects à partir des caractéristiques
du trafic réseau.

### Limites
Les données sont générées artificiellement. Les seuils et
comportements simulés ne couvrent pas toutes les anomalies
possibles dans un environnement réel.

---

## 3. Cadre expérimental

- Environnement : Google Colab
- Langage : Python
- Bibliothèques : Pandas et Scikit-learn
- Données : événements synthétiques
- Périmètre : expérimentation locale et autorisée
- Aucun réseau externe ni système réel ciblé.

## 4. Conclusion

Les deux scénarios fournissent des jeux de données reproductibles
pour tester la détection d'événements suspects et évaluer
les approches de classification.
