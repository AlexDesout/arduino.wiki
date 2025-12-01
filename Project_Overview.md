# Aperçu du projet

![Diagramme général](assets/images/diagram_general.png)

## Diagramme général
(insérer image)

## Rôle de chaque composant
- **GSR Sensor** : mesure la conductance de la peau.
- **Arduino** : lit les capteurs et contrôle les sorties (OLED, buzzer).
- **MQTT Broker** : relais pour envoyer les données vers Node-RED.
- **Node-RED Dashboard** : visualise les données et déclenche alertes.
- **OLED Display** : affichage des valeurs principales en temps réel.
- **Buzzer GT520** : alerte sonore selon seuils définis.

> **Pourquoi ce projet ?**  
Permet de mesurer la réponse physiologique de l’utilisateur et de l’intégrer dans le projet Home Trainer pour ajuster l’entraînement.