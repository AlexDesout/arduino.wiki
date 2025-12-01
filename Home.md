# Module Santé pour Home Trainer

![Prototype du module](assets/images/prototype.jpg)

## Résumé rapide
Ce module basé sur **Arduino** mesure la **GSR (Galvanic Skin Response)*, envoie les données via **MQTT** vers **Node-RED**, et déclenche un **buzzer GT520** et affiche le niveau de stress (faible, moyen, élevé) sur l'écran OLED selon des seuils définis.

---

## Table des matières
- [Project Overview](Project_Overview.md)
- [Prerequisites](Prerequisites.md)
- [Parts Required](Parts_Required.md)
- [Wiring / Circuit Diagram](Wiring_Circuit.md)
- [Firmware](Firmware.md)
- [Node-RED](NodeRED.md)
- [Tests & Results](Tests_Results.md)
- [Conclusion & Improvements](Conclusion_Improvements.md)


**Rôle de chaque composant :**
- GSR Sensor : mesure la conductance de la peau
- Arduino : lit les capteurs et contrôle les sorties
- MQTT Broker : relai des données vers Node-RED
- Node-RED Dashboard : visualisation et alertes
- OLED Display : affichage en temps réel
- Buzzer GT520 : alertes sonores selon seuils

> Pourquoi ce projet : mesurer la réponse physiologique et intégrer le module dans Home Trainer.

---

## Prérequis
- [Node-RED](https://www.youtube.com/watch?v=FErbbMu88HA)
- [MQTT Broker Mosquitto](https://www.youtube.com/watch?v=5VuUNGnq9UM&t=275s)
- PlatformIO / Arduino IDE (compiler et téléverser le firmware)

---

## Composants nécessaires

| Composant | Référence / Lien officiel | Notes |
|-----------|--------------------------|-------|
| Arduino | - | Microcontrôleur principal |
| Grove GSR Sensor | [SeeedStudio](https://wiki.seeedstudio.com/Grove-GSR_Sensor/) | Mesure GSR |
| Grove OLED 0.96" | [SeeedStudio](https://wiki.seeedstudio.com/Grove-OLED_Display_0.96inch/) | Affichage valeurs |
| Buzzer GT520 | [Gotronic PDF](https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf) | Alertes sonores |
| Câbles Grove / Dupont | - | Connexions |
| Breadboard | - | Montage temporaire |
| Alimentation 5V/3.3V | - | Pour Arduino et capteurs |

---

## Schéma & câblage

**Schéma Fritzing / logique :**
![Schéma Fritzing](assets/images/circuit_fritzing.png)

**Tableau des connexions Arduino :**

| Composant | Broche Arduino | Notes |
|-----------|----------------|-------|
| GSR Sensor | A0 | ADC 10 bits |
| OLED 0.96" | SDA / SCL | I2C |
| Buzzer GT520 | D5 | Déclenchement selon seuil |

---

## Firmware (Code essentiel)

```cpp
// Lecture GSR
float gsr_raw = analogRead(A0);
float gsr_uS = gsr_raw * (5.0 / 1023.0); // Normalisation approximative

// Envoi MQTT
client.publish("home-trainer/gsr", String(gsr_uS).c_str());

// Buzzer / alertes
if(gsr_uS > seuil) {
    digitalWrite(BUZZER_PIN, HIGH);
} else {
    digitalWrite(BUZZER_PIN, LOW);
}

// OLED Display
// Affichage cyclique : GSR, statut buzzer

