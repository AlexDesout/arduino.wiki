# Prise de Recul sur le Projet

## Intégration du module GSR dans le Home Trainer

### Fonctionnement en conditions contrôlées

Le module fonctionne correctement lors des tests sur table :
- ✅ Acquisition GSR stable (lecture toutes les 10s)
- ✅ Communication MQTT fiable vers Node-RED
- ✅ Dashboard web réactif avec visualisation temps réel

### Problématiques identifiées en usage réel

L'intégration dans un contexte sportif (Home Trainer) révèle plusieurs limitations majeures :

#### 1. Contraintes du capteur GSR

| Problème | Impact |
|----------|--------|
| **Contact instable** | Perte de signal dès que la main bouge |
| **Transpiration** | Fausse les mesures (+30% de conductance) |
| **Gants nécessaires** | Inconfort utilisateur, installation longue |

#### 2. Ambiguïté de la mesure

Le GSR ne distingue pas :
- Le stress psychologique (anxiété, concentration)
- L'effort physique naturel (accélération cardiaque, transpiration)
- La température corporelle (vasodilatation)

**Résultat :** La notion de "stress" perd son sens pendant l'activité physique.

### Conclusion sur l'intégration

Le module GSR constitue une **démonstration technologique valable** (chaîne IoT complète), mais **n'est pas adapté** à un usage sportif réel. Pour un Home Trainer finalisé, d'autres capteurs seraient bien plus pertinents : fréquence cardiaque, cadence, puissance, respiration.

---

## Ouverture et perspectives d'amélioration

### Capteurs alternatifs recommandés

#### Capteur de fréquence cardiaque (MAX30102)

**Avantages par rapport au GSR :**
- Métrique universellement reconnue en sport (BPM, zones d'effort)
- Non invasif : clip au doigt ou bracelet au poignet
- Peu sensible à la transpiration
- Interprétation claire et directe

**Implémentation estimée :** 2 jours de développement

#### Autres capteurs pertinents

- **Cadence de pédalage** : Capteur magnétique ou accéléromètre
- **Puissance développée** : Mesure de la résistance du vélo
- **Respiration** : Ceinture thoracique
- **Température corporelle** : Capteur infrarouge sans contact

### Vision d'un dashboard santé complet

Avec un ensemble de capteurs adaptés, il serait possible de créer un véritable **tableau de bord santé** :
- Suivi en temps réel : HR, cadence, puissance, calories
- Analyse des zones d'effort (repos, endurance, seuil, VO2max)
- Historique et progression sur plusieurs semaines
- Recommandations personnalisées d'entraînement

### Défis techniques à relever

- **Fiabilité des données** malgré les mouvements
- **Confort utilisateur** sans équipement gênant
- **Autonomie énergétique** (batterie au lieu d'USB)
- **Connexion réseau stable** hors du cadre scolaire
- **Intégration multi-capteurs** dans un système compact

---

## Analyse critique du système actuel

### Limites identifiées

#### 1. Inadéquation capteur/contexte

**Problème :** Le GSR est conçu pour des tests psychologiques (détecteur de mensonge, mesure d'émotions), pas pour le monitoring sportif.

**Cause :** Contrainte matérielle (capteurs disponibles au laboratoire).

**Leçon apprise :** Toujours valider l'adéquation capteur/use case **avant** le développement.

#### 2. Seuils de stress arbitraires

Les seuils définis dans le code (400/650) sont basés sur quelques tests empiriques seulement, sans validation statistique.

**Impact :** Alertes inadaptées selon les profils utilisateurs (peau sèche vs peau moite).

**Amélioration possible :** Calibration automatique au démarrage de chaque session.

#### 3. Absence de tests utilisateurs

Nous n'avons pas réalisé de protocole de test formel (N utilisateurs, scénarios variés, questionnaire satisfaction).

**Conséquence :** Limites découvertes tardivement dans le projet.

**Si c'était à refaire :** Tests dès la semaine 2 pour valider les hypothèses.

#### 4. Pas de persistance des données

Les données sont perdues si Node-RED redémarre ou si la connexion est interrompue.

**Solution future :** Base de données locale (InfluxDB) pour historique et analyse longitudinale.

---

### Points forts validés

#### 1. Maîtrise de la chaîne IoT complète

Nous avons validé l'intégralité du parcours technique :
- **Hardware** : Arduino, capteurs, communication I2C
- **Réseau** : WiFi, MQTT, WebSocket
- **Backend** : Node-RED, traitement des données
- **Frontend** : Dashboard web avec Chart.js

**Compétence acquise :** Capacité à architecturer un système IoT de bout en bout.

#### 2. Architecture modulaire

Chaque composant est découplé et remplaçable :
- Arduino peut être remplacé par un ESP32 natif
- Le capteur GSR peut être échangé contre un MAX30102
- Le dashboard web peut être porté en application mobile

**Valeur :** Code réutilisable pour de futures itérations du Home Trainer.

#### 3. Innovation WebSocket

La création d'un dashboard web personnalisé va au-delà des attentes du projet :
- Visualisation temps réel avec Chart.js
- Export JSON des sessions
- Chronométrage automatique
- Base pour une future application mobile

---

### Ce que nous avons appris

**Compétences techniques :**
- Prototypage rapide (idée → prototype fonctionnel en 4 semaines)
- Debug de systèmes distribués (Arduino, MQTT, Node-RED, navigateur)
- Intégration de technologies hétérogènes

**Compétences méthodologiques :**
- Validation itérative (tester chaque brique indépendamment)
- Documentation continue (wiki alimenté au fil du développement)
- Gestion des contraintes matérielles

**Compétences relationnelles :**
- Travail en binôme avec répartition des tâches
- Synchronisation avec d'autres groupes (topics MQTT partagés)
- Humilité technique (accepter les limites du GSR)

---

### Si c'était à refaire

**Changements prioritaires :**
1. Choisir un capteur HR (MAX30102) dès le départ
2. Mettre en place des tests utilisateurs dès la semaine 2
3. Ajouter une base de données pour la persistance
4. Documenter au fil de l'eau plutôt qu'en fin de projet

**Ce qu'on garderait tel quel :**
1. Architecture MQTT/WebSocket (efficace et modulaire)
2. Interface web avec Chart.js (fonctionnelle et moderne)
3. Protocole de commande composite `PLAY_XXX;OLED:texte` (optimisation pertinente)
4. Structure du code Arduino (claire et maintenable)

---

## Conclusion

Ce projet constitue une **preuve de concept réussie** d'un système de monitoring physiologique temps réel, malgré l'inadéquation du capteur GSR au contexte sportif.

### Bilan pédagogique
**Objectif atteint :** Nous avons maîtrisé le prototypage rapide d'un système IoT complet, de l'Arduino jusqu'au dashboard web, en passant par MQTT, Node-RED et les WebSockets.

### Bilan technique
Le module actuel est une **base architecturale solide** pour un futur Home Trainer instrumenté. Il suffirait de remplacer le capteur GSR par un capteur de fréquence cardiaque pour obtenir un système exploitable.

### Auto-évaluation
- ✅ Système opérationnel et réactif
- ✅ Documentation complète et honnête
- ⚠️ Capteur inadapté (contrainte matérielle assumée)
- 🚀 Excellente base pour itérations futures