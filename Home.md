# Module Santé sur Arduino

<img width="852" height="473" alt="capteurs" src="https://github.com/user-attachments/assets/f8ade581-3373-410c-b79f-fe3b877c10d7" />


Un module basé sur **Arduino** mesurant la **GSR (Galvanic Skin Response)**, affichant les informations sur un écran OLED, jouant des mélodies adaptées selon le niveau de stress, envoyant les données via **MQTT** vers Node-RED et un **dashboard web** via WebSocket.

---

## Diagramme général

(à faire)


### Rôle de chaque composant
- **GSR Sensor** : mesure la conductance de la peau  
- **Arduino** : lit le capteur, contrôle le buzzer et l’écran  
- **MQTT Broker** : relai des données vers Node-RED  
- **Node-RED Dashboard** : visualisation et alertes  
- **OLED Display** : affichage en temps réel  
- **Buzzer GT520** : alertes sonores selon seuils  

> **Pourquoi ce projet ?** Mesurer la réponse physiologique et intégrer le module dans Home Trainer.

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

**Tableau des connexions Arduino :**

| Composant | Broche Arduino | Notes |
|-----------|----------------|-------|
| GSR Sensor | A0 | ADC 10 bits |
| OLED 0.96" | SDA / SCL | I2C |
| Buzzer GT520 | D3 | Musique selon seuil |

**Schéma Fritzing / logique :**
![Schéma Fritzing](assets/images/circuit_fritzing.png)

---

## Schéma électrique simplifié
<img width="800" height="640" alt="circuit_image (1)" src="https://github.com/user-attachments/assets/70f025c3-b30d-4e2e-9cae-3def971a84b2" />

---

## Screenshots
<img width="1119" height="441" alt="Capture d&#39;écran 2025-12-01 213435" src="https://github.com/user-attachments/assets/265ac9ad-acf4-4265-a798-0b02b59712a3" />
<img width="654" height="631" alt="Capture d&#39;écran 2025-12-01 213600" src="https://github.com/user-attachments/assets/e8124010-7865-43fe-93ba-7d8c745e8136" />


---


## Firmware Arduino

### Librairies utilisées
- `Arduino.h`  
- `WiFi.h`  
- `PubSubClient.h` (MQTT)  
- `U8g2lib.h` (OLED)  
- `Wire.h` (I2C)  

### Fonctionnalités principales
1. Lecture GSR et publication MQTT toutes les 10 secondes  
2. Réception des commandes via MQTT pour musique + OLED  
3. Affichage cyclique du niveau de stress sur OLED  
4. Buzzer joue mélodies adaptées (LOW, MEDIUM, HIGH)  
5. Connexion WiFi et envoi de l’adresse MAC pour identification  

### Snippet essentiel

```cpp
void mqttCallback(char* topic, byte* payload, unsigned int length){
    String msg = "";
    for(int i=0;i<length;i++) msg += (char)payload[i];

    int sep = msg.indexOf(';');
    if(sep != -1){
        String cmd = msg.substring(0, sep);
        String oled = msg.substring(sep+1);

        if(cmd == "PLAY_LOW") playMelody(tune_low, dur_low, sizeof(tune_low)/sizeof(int));
        else if(cmd == "PLAY_MID") playMelody(tune_mid, dur_mid, sizeof(tune_mid)/sizeof(int));
        else if(cmd == "PLAY_HIGH") playMelody(tune_high, dur_high, sizeof(tune_high)/sizeof(int));

        if(oled.startsWith("OLED:")){
            String text = oled.substring(5);
            showText(text);
        }
    } else {
        if(msg == "PLAY_LOW") playMelody(tune_low, dur_low, sizeof(tune_low)/sizeof(int));
        else if(msg == "PLAY_MID") playMelody(tune_mid, dur_mid, sizeof(tune_mid)/sizeof(int));
        else if(msg == "PLAY_HIGH") playMelody(tune_high, dur_high, sizeof(tune_high)/sizeof(int));
    }
}

void loop() {
  if (!mqtt_client.connected()) connectMQTT();
  mqtt_client.loop();

  if (millis() - lastPub > 10000) {
    int value = analogRead(GSR_PIN);
    mqtt_client.publish(topic_gsr, String(value).c_str());
    lastPub = millis();
  }
}
```
## Node-RED Flow

- **Entrée MQTT GSR** → **Calcul du stress** → **Dashboard + alertes + MQTT commandes**  
- **Commandes musicales et OLED** renvoyées sur `homeTrainerCastres/Group3-A/CMD`  
- **WebSocket** envoie la valeur GSR vers le dashboard web personnalisé  

**Screenshot du dashboard Node-RED :**
<img width="898" height="642" alt="image" src="https://github.com/user-attachments/assets/c9bd4b04-75b0-49ce-809e-8d25ee4e7205" />
**Extrait JSON du flow :**  
```json
[
  {
    "id": "mqtt_in_gsr",
    "type": "mqtt in",
    "topic": "homeTrainerCastres/Group3-A/GSR",
    "broker": "98d5fac648a03327"
  },
  {
    "id": "function_stress",
    "type": "function",
    "func": "let gsr = Number(msg.payload);\nlet cmd=''; let oledText='';\nif(gsr<400){cmd='PLAY_LOW'; oledText='STRESS: LOW';} else if(gsr<650){cmd='PLAY_MID'; oledText='STRESS: MEDIUM';} else {cmd='PLAY_HIGH'; oledText='STRESS: HIGH';}\nmsg.payload=cmd+';OLED:'+oledText;\nreturn msg;"
  },
  {
    "id": "mqtt_out_cmd",
    "type": "mqtt out",
    "topic": "homeTrainerCastres/Group3-A/CMD"
  },
  {
    "id": "010b99dece89a19c",
    "type": "websocket out",
    "path": "/ws/stress"
  }
] ```

## WebSocket Dashboard (Site Web)

Cette section présente l’interface web que nous avons développée pour visualiser le niveau de stress en temps réel via WebSocket.  
Contrairement au dashboard Node-RED, cette interface est **entièrement personnalisée**, dynamique, et affiche un graphique mis à jour instantanément.

---

## ⚡ Objectif de la WebSocket

L’idée est de transmettre la valeur du capteur GSR **en direct** depuis Node-RED vers une page web.  
Cela permet :

- un **dashboard léger** et accessible depuis n’importe quel navigateur ;
- une **visualisation fluide** du signal GSR ;
- la possibilité d’ajouter des fonctionnalités spécifiques (export JSON, timer, interaction utilisateur) ;
- une **base préparatoire** pour une future application mobile ou interface finale utilisateur.

---

## 📡 Mise en place de la WebSocket dans Node-RED

Node-RED permet de créer très simplement un serveur WebSocket via le nœud **`websocket out`**.

### Étapes :

1. Ajouter un nœud **WebSocket Out** (`ws out`).
2. Créer une nouvelle connexion WebSocket :
   - Exemple d’URL :  
     ```
     ws://<adresse-ip-node-red>:1880/ws/stress
     ```
3. Relier la sortie du traitement GSR (ou l’entrée MQTT contenant la valeur) vers ce nœud.
4. Déployer.

Dès lors, chaque valeur GSR reçue par Node-RED est automatiquement envoyée à la page web connectée.

---

## 🖥️ Fonctionnement général de l’interface Web

Le fichier principal gère :

- la **connexion WebSocket** ;
- la **réception de la valeur GSR** ;
- l’affichage texte *stress actuel* + *moyenne* ;
- la mise à jour d’un **graphique Chart.js** ;
- le mode **Play / Pause** ;
- un système d’**export JSON** après capture de 60 s.

---

## 💬 Connexion WebSocket

```javascript
const ws = new WebSocket("ws://172.20.10.12:1880/ws/stress");

ws.onopen = () => {
    statusDiv.textContent = "✅ Connecté au WebSocket Node-RED";
};



