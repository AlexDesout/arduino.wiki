# Module Santé sur Arduino

<img width="852" height="473" alt="capteurs" src="https://github.com/user-attachments/assets/f8ade581-3373-410c-b79f-fe3b877c10d7" />


Un module basé sur **Arduino** mesurant la **GSR (Galvanic Skin Response)**, affichant les informations sur un écran OLED, jouant des mélodies adaptées selon le niveau de stress, envoyant les données via **MQTT** vers Node-RED et un **dashboard web** via WebSocket.

---

## Diagramme général

<img width="853" height="404" alt="image" src="https://github.com/user-attachments/assets/2d7c24b3-cfe3-4583-80f4-d2052258bfe8" />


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

---

## Schéma électrique simplifié
<img width="800" height="640" alt="circuit_image (1)" src="https://github.com/user-attachments/assets/70f025c3-b30d-4e2e-9cae-3def971a84b2" />

---

## Firmware Arduino (ESP32)

Le firmware de l'ESP32 est conçu comme une architecture **multi-services**. Il ne se contente pas de lire un capteur ; il gère en parallèle la connectivité réseau, le traitement des commandes et le feedback utilisateur (visuel et sonore).

---

### Environnement Technique

Le projet s'appuie sur plusieurs bibliothèques standards pour assurer la robustesse des communications et de l'affichage :

| Librairie | Rôle |
| :--- | :--- |
| `WiFi.h` | Gestion de la couche réseau et de la connexion au point d'accès. |
| `PubSubClient.h` | Implémentation du protocole MQTT (Publish/Subscribe). |
| `U8g2lib.h` | Moteur graphique pour l'écran OLED SSD1306 (performances supérieures à Adafruit). |
| `Wire.h` | Communication I2C pour l'écran. |

---

### ⚙️ Architecture du Logiciel

Le code est structuré de manière **non-bloquante**. L'utilisation de la fonction `delay()` a été proscrite au profit de `millis()` pour garantir que l'ESP32 reste à l'écoute du réseau en permanence.

#### 1. Service de Monitoring (GSR)
Le capteur GSR est échantillonné toutes les 10 secondes. La valeur brute (0-1023) est immédiatement publiée sur le topic MQTT dédié.

```cpp
// Publication périodique de la valeur GSR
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

#### 2. Service de Rétroaction (Musique & OLED)
L'ESP32 agit comme un actionneur intelligent. Il reçoit des messages complexes du serveur Node-RED et les interprète via un **mini-protocole de communication** que nous avons défini.

| Commande reçue | Action Physique | État Visualisé |
| :--- | :--- | :--- |
| `PLAY_LOW` | Mélodie calme (Buzzer) | État de Repos |
| `PLAY_MID` | Mélodie modérée | Stress Modéré |
| `PLAY_HIGH` | Mélodie rapide/alerte | Stress Élevé |
| `OLED:Texte` | Affichage dynamique | Message personnalisé |



---

### Focus Technique : Parsing des messages (Callback)

Pour réduire le nombre de messages circulant sur le réseau, nous avons implémenté un système de **parsing** (analyse) permettant d'envoyer une commande sonore et une commande visuelle dans un seul paquet MQTT, séparés par un point-virgule `;`.

```cpp
void mqttCallback(char* topic, byte* payload, unsigned int length){
    String msg = "";
    for(int i=0; i<length; i++) msg += (char)payload[i];

    // Recherche du séparateur de protocole
    int sep = msg.indexOf(';');
    
    if(sep != -1){
        // Extraction des deux ordres distincts
        String musicCmd = msg.substring(0, sep);
        String oledText = msg.substring(sep+1);

        // Exécution simultanée
        triggerMusic(musicCmd); 
        if(oledText.startsWith("OLED:")) {
            showOnScreen(oledText.substring(5));
        }
    } else {
        // Traitement d'une commande simple
        triggerMusic(msg);
    }
}
```

### Robustesse et Résilience

Le firmware intègre une routine de surveillance du lien Wi-Fi et du Broker MQTT. En cas de perte de connexion, l'ESP32 tente une reconnexion automatique sans bloquer l'exécution locale du code, assurant ainsi la continuité du service dès le rétablissement du réseau.

---

## Node-RED : Le Cœur Logique du Système

Node-RED agit comme une **passerelle intelligente (Gateway)**. Il centralise les données capteurs, traite la logique de décision et redistribue les flux vers les différentes interfaces (Dashboard, MQTT et WebSocket).

---

### ⚙️ Architecture du Flux

Le traitement des données suit une chaîne logique optimisée pour le temps réel :

1.  **Collecte** : Réception de la valeur GSR brute via le topic MQTT `homeTrainerCastres/Group3-A/GSR`.
2.  **Analyse** : Calcul du niveau de stress et génération des ordres de feedback via un nœud "Function".
3.  **Action** : Publication des commandes combinées (Buzzer + OLED) sur le topic `homeTrainerCastres/Group3-A/CMD`.
4.  **Diffusion Web** : Transmission instantanée de la donnée vers l'interface utilisateur personnalisée via un canal **WebSocket** (`/ws/stress`).

---

### Algorithme de Calcul du Stress

Nous avons implémenté un script JavaScript pour convertir la valeur analogique en ordres concrets. Ce nœud prépare un message "packagé" qui réduit la charge réseau en envoyant deux instructions en un seul paquet.

```javascript
// Extraction de la valeur brute
let gsr = Number(msg.payload);
let cmd = ''; 
let oledText = '';

// Logique de détermination des seuils
if (gsr < 400) {
    cmd = 'PLAY_LOW'; 
    oledText = 'STRESS: LOW';
} else if (gsr < 650) {
    cmd = 'PLAY_MID'; 
    oledText = 'STRESS: MEDIUM';
} else {
    cmd = 'PLAY_HIGH'; 
    oledText = 'STRESS: HIGH';
}

// Construction du message combiné (Protocole personnalisé)
// Format : "COMMANDE_SONORE;OLED:Texte_à_afficher"
msg.payload = cmd + ';OLED:' + oledText;

return msg;
```

### Visualisation et Monitoring

En plus de l'interface web personnalisée, un **Dashboard Node-RED** a été configuré. Il sert d'outil de diagnostic rapide pour valider les seuils de stress et vérifier la bonne réception des messages MQTT sans avoir recours à des outils tiers.

#### Screenshot du Dashboard de contrôle :
<img width="898" height="642" alt="Dashboard Node-RED" src="https://github.com/user-attachments/assets/c9bd4b04-75b0-49ce-809e-8d25ee4e7205" />

#### Screenshot de l'interface liée au Dashboard :
<img width="654" height="631" alt="Capture d&#39;écran 2025-12-01 213600" src="https://github.com/user-attachments/assets/e8124010-7865-43fe-93ba-7d8c745e8136" />

---

> [!TIP]
> **Note technique** : Le nœud **WebSocket out** est configuré pour diffuser les données en mode **"Broadcast"**. Cette architecture permet à plusieurs clients (navigateurs, tablettes ou smartphones) de visualiser la session de test en temps réel et de manière synchrone.

---

## WebSocket – Accès temps réel aux données GSR

L’intégration d’une **WebSocket** est une brique stratégique du projet. Elle permet de s'affranchir des limites du dashboard natif pour diffuser les données physiologiques vers n'importe quelle interface web personnalisée.

---

### 1. Pourquoi ce choix technique ?

Contrairement à une requête classique (où le client demande une info au serveur), la WebSocket établit un **tunnel permanent**. 

* **Réactivité** : Les données sont "poussées" par Node-RED dès qu'elles arrivent de l'Arduino. C'est idéal pour le signal GSR qui nécessite une visualisation fluide.
* **Découplage** : Cette architecture sépare la logique de calcul (Back-end sur Node-RED) de l'interface visuelle (Front-end). On peut ainsi modifier le design de l'application sans jamais toucher au code de l'Arduino.
* **Multi-utilisateurs** : Plusieurs clients peuvent se connecter simultanément au même flux de données.

---

### 2. Mise en place du serveur (Node-RED)

La création du point d'accès s'effectue via un nœud **`websocket out`**. Il agit comme un pont (bridge) entre le protocole MQTT et le Web.

* **Point d'accès (Endpoint)** : `ws://[IP_NODE_RED]:1880/ws/stress`  
  Remplacez `[IP_NODE_RED]` par l'adresse IP de votre serveur Node-RED.
* **Données (Payload)** : Le serveur diffuse une chaîne de caractères (String) contenant la valeur brute de conductance (0-1023).
* **Diffusion (Broadcast)** : Permet à plusieurs utilisateurs de suivre la session simultanément, utile pour un coach ou plusieurs observateurs.


⚠️ En environnement local, il est nécessaire de vérifier que les connexions WebSocket sont autorisées (pare-feu, réseau local, etc.).

> **Note technique** : Le nœud WebSocket est configuré en mode "Listen on", ce qui signifie que c'est le serveur Node-RED qui attend que le navigateur vienne se connecter à lui.

---

### 3. Développement de l'Interface Client

Le script JavaScript de la page web gère le cycle de vie de la donnée.  
Voici un exemple complet des principaux événements d’une WebSocket côté client :

```javascript
// Création de la connexion WebSocket
const socket = new WebSocket('ws://[IP_NODE_RED]:1880/ws/stress');

// Connexion ouverte
socket.onopen = () => {
    console.log("✅ Connecté au serveur WebSocket");
    statusDiv.textContent = "✅ Connecté";
    statusDiv.style.color = "green";
};

// Réception d'un message (valeur GSR)
socket.onmessage = (event) => {
    const value = Number(event.data); // conversion en nombre
    maFonctionGraphique(value);       // mise à jour du graphique
    calculerMoyenneStress(value);     // calcul de la moyenne
};

// Gestion des erreurs
socket.onerror = (error) => {
    console.error("❌ Erreur WebSocket:", error);
    statusDiv.textContent = "❌ Erreur WebSocket";
    statusDiv.style.color = "red";
};

// Fermeture de la connexion
socket.onclose = () => {
    console.warn("⚠️ WebSocket fermé");
    statusDiv.textContent = "⚠️ WebSocket fermé";
    statusDiv.style.color = "orange";
};
```
### 4. Fonctionnalités avancées de l'Interface

L'interface web dépasse le simple affichage de données ; elle sert de **démonstrateur** pour illustrer la flexibilité du système une fois la donnée extraite de l'environnement Arduino vers un navigateur moderne.

#### Visualisation en Temps Réel (Chart.js)
Grâce à l'intégration de la bibliothèque **Chart.js**, nous transformons le flux de chiffres bruts en une courbe dynamique et fluide.

* **Analyse visuelle** : cette visualisation permet de détecter immédiatement des tendances de stress ou des réponses électrodermales invisibles sur un simple afficheur LCD.
* **Réactivité** : le graphique se met à jour à chaque message reçu via le tunnel WebSocket.

**Exemple de code minimal :**

```javascript
// Connexion WebSocket
const socket = new WebSocket('ws://[IP_NODE_RED]:1880/ws/stress');

// Initialisation Chart.js
const ctx = document.getElementById('stressChart').getContext('2d');
const stressChart = new Chart(ctx, {
    type: 'line',
    data: { labels: [], datasets: [{ label: 'Stress GSR', data: [], borderColor: 'green', fill: false }] },
    options: { animation: false, scales: { y: { suggestedMin: 0, suggestedMax: 1023 } } }
});

// Réception des données
socket.onmessage = (event) => {
    // Conversion de la donnée texte en nombre
    const value = Number(event.data); // Payload attendu : entier 0-1023
    // Mise à jour graphique
    stressChart.data.labels.push('');
    stressChart.data.datasets[0].data.push(value);
    if(stressChart.data.labels.length > 50) {
        stressChart.data.labels.shift();
        stressChart.data.datasets[0].data.shift();
    }
    stressChart.update();
};
```

#### Intelligence Logicielle et Filtrage

Déporter les calculs côté client permet d’ajouter une couche d’intelligence sans alourdir l’Arduino :

* **Lissage des données** : moyenne glissante pour filtrer le bruit de mesure.
* **Chronométrage automatique** : normalisation des sessions (ex. 60 secondes) pour comparer les résultats entre utilisateurs.

#### Persistance et Exportation (JSON)

L’interface permet d’exporter les données pour un suivi à long terme :

* **Export dynamique** : téléchargement instantané des mesures à la fin de la séance.
* **Interopérabilité** : format JSON compatible avec d’autres logiciels de suivi ou d’analyse.
* **Exemple JSON exporté** :

```json
{
  "name": "Utilisateur1",
  "values": [512, 530, 495, 500],
  "average": 509.25
}
```


---

**Aperçu de l'interface et de ses outils :**

<img width="1119" height="441" alt="Capture d&#39;écran 2025-12-01 213435" src="https://github.com/user-attachments/assets/265ac9ad-acf4-4265-a798-0b02b59712a3" />

### 5. Intérêt pour le projet Home Trainer

L’intégration d’une WebSocket et d’une interface web personnalisable apporte plusieurs avantages stratégiques pour le projet **Home Trainer**.

#### Personnalisation de l’expérience utilisateur
Chaque coach ou utilisateur peut disposer d’un tableau de bord adapté à ses besoins :
* Choix des métriques à afficher (GSR, fréquence cardiaque, etc.).
* Design et organisation des graphiques et indicateurs.
* Interaction en temps réel avec la session (lancer, mettre en pause, exporter les données).

### Interopérabilité et modularité
Les données collectées peuvent être exploitées par différents systèmes ou applications :
* Applications web ou mobiles externes.
* Logiciels d’analyse statistique ou de suivi de performance.
* Intégration facile de nouveaux capteurs ou modules sans modifier le microcontrôleur.

#### Collecte et analyse avancée
L’architecture permet de centraliser les informations issues de plusieurs capteurs et utilisateurs pour obtenir des statistiques globales et des tendances sur le stress et la performance.

#### Découplage Front-End / Back-End
* L’Arduino se concentre sur la collecte des données physiologiques.
* Node-RED gère le traitement et la diffusion via MQTT/WebSocket.
* L’interface web ne s’occupe que de l’affichage, des calculs légers et de l’interaction avec l’utilisateur, permettant une maintenance et une évolution simplifiées.

#### Base pour évolutions futures
Cette architecture prépare le projet à accueillir de nouvelles fonctionnalités :
* Nouvelles métriques ou capteurs.
* Analyse en temps réel plus complexe.
* Interface multi-utilisateur ou collaborative pour le suivi de sessions collectives.

> L’ensemble crée un système flexible, évolutif et adapté aux besoins du Home Trainer, offrant un suivi précis et interactif du stress et de la performance pendant l’entraînement.





