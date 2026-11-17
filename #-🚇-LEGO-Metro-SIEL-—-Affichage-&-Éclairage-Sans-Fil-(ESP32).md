
Système embarqué permettant de piloter sans fil (via Wi-Fi) l'éclairage et les panneaux d'information voyageurs (type SIEL) d'une station de métro **LEGO** installée sous des bâtiments *Modulars 32×32*.

---

## 🎯 Contraintes & Intégration LEGO

* **Emprise au sol de la station :** Plaques de base `8×16` / `16×32` (réf. `2748` / `3857`) sous structure *Modular* `32×32`.
* **Encombrement maximal de l'afficheur :** Ne dépasse pas les dimensions d'une **Tile 2×4** (réf. `87079`), soit **15,8 mm × 31,8 mm**.
* **Montage sans modification des briques :** Intégration par technique *SNOT* (tenons sur le côté) et passage des câbles fins (AWG 30) entre les tenons et sous les quais.

---

## 🛠️ Nomenclature Matérielle (BOM)

| Composant | Référence / Spécification | Quantité | Rôle dans la maquette |
| :--- | :--- | :---: | :--- |
| **Microcontrôleur** | ESP32 DevKit V1 (ou ESP32-C3) | 1 | Serveur Web Wi-Fi et contrôle logique |
| **Écran de quai** | OLED 0.91" I2C (128×32 px, SSD1306) | 1 à 2 | Affichage destination & temps d'attente (format Tile 2×4) |
| **Éclairage station** | LED 3 mm blanc chaud + Résistances 220 Ω | 4 à 8 | Éclairage des quais et couloirs |
| **Détection train** *(Optionnel)* | Capteur à effet Hall `A3144` + Aimant néodyme | 1 | Détection automatique de l'arrivée de la rame |
| **Câblage** | Fil souple fin type Wrapping `AWG 30` | ~2 m | Dissimulation invisible dans les murs LEGO |
| **Alimentation** | Bloc secteur USB `5V / 2A` | 1 | Alimentation générale dissimulée dans le sous-sol |

---

## 🔌 Schéma de Câblage

### 1. Bus I2C (Écrans OLED 0.91")
Le bus I2C permet de chaîner plusieurs écrans de quai sur seulement 4 fils.

| Broche Écran OLED | Broche ESP32 | Remarque |
| :--- | :--- | :--- |
| **VCC** | `3.3V` | Alimentation logique |
| **GND** | `GND` | Masse commune |
| **SDA** | `GPIO 21` | Données I2C |
| **SCL** | `GPIO 22` | Horloge I2C |

> **Note Multi-Quais :** L'adresse I2C par défaut est `0x3C`. Pour piloter un second quai indépendamment sur les mêmes fils, déplacez la résistance SMD `0x3C -> 0x3D` au dos du second écran.

### 2. Éclairage & Capteur de passage
* **Zone Éclairage Quai :** Anode (+) sur `GPIO 2` via résistance `220 Ω` → Cathode (-) sur `GND`.
* **Capteur Effet Hall (sous rail) :** `VCC` sur `3.3V`, `GND` sur `GND`, `OUT` sur `GPIO 4` (avec résistance pull-up interne activée).

---

## 💻 Installation & Déploiement

### Prérequis logiciels
1. Installer l'[IDE Arduino](https://arduino.cc) avec le support des cartes **ESP32** (Espressif Systems).
2. Installer les bibliothèques suivantes via le gestionnaire de bibliothèques Arduino :
   * `Adafruit GFX Library`
   * `Adafruit SSD1306`

### Configuration Wi-Fi
Dans le fichier `src/main.ino`, renseignez vos identifiants réseau ou activez le mode Point d'Accès (recommandé pour les expositions) :
```cpp
// Mode réseau local domestique
const char* ssid = "VOTRE_RESEAU_WIFI";
const char* password = "VOTRE_MOT_DE_PASSE";

// Alternative exposition (sans box internet) :
// WiFi.softAP("LEGO_Metro_Control");
```

---

## 📂 Structure du Dépôt

```text
lego-metro-esp32/
├── docs/
│   ├── schema_cablage.png       # Diagramme Fritzing / KiCad
│   └── integration_snot.pdf     # Notice de montage des briques LEGO autour de l'OLED
├── src/
│   └── lego_metro_siel.ino      # Code source principal ESP32 (Serveur Web + OLED + LED)
├── .gitignore
└── README.md                    # Documentation technique du projet
```

---

## 🚀 Code Source (`src/lego_metro_siel.ino`)

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

const char* ssid = "VOTRE_WIFI";
const char* password = "VOTRE_MOT_DE_PASSE";

WebServer server(80);
const int pinEclairage = 2;

String destination = "M1 LA DEFENSE";
String infoQuai = "Prochain : 2 min";
bool lumiereActive = true;

void updateOLED() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);
  
  display.setCursor(2, 3);
  display.println(destination);
  
  display.drawLine(0, 14, 128, 14, SSD1306_WHITE);
  
  display.setCursor(2, 19);
  display.println(infoQuai);
  display.display();
}

void handleRoot() {
  String html = "<!DOCTYPE html><html><head><meta name='viewport' content='width=device-width, initial-scale=1'></head>";
  html += "<body style='font-family:sans-serif; max-width:400px; margin:auto; padding:20px;'>";
  html += "<h2>🚇 Station Metro LEGO</h2>";
  html += "<form action='/update' method='POST'>";
  html += "<label>Direction :</label><br><input type='text' name='dest' maxlength='20' value='" + destination + "' style='width:100%;'><br><br>";
  html += "<label>Information quai :</label><br><input type='text' name='info' maxlength='20' value='" + infoQuai + "' style='width:100%;'><br><br>";
  html += "<input type='submit' value='Mettre a jour ecran' style='width:100%; padding:10px;'>";
  html += "</form><hr>";
  html += "<p><a href='/led?state=1'><button>💡 Allumer Station</button></a> ";
  html += "<a href='/led?state=0'><button>🌑 Eteindre</button></a></p>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

void handleUpdate() {
  if (server.hasArg("dest")) destination = server.arg("dest");
  if (server.hasArg("info")) infoQuai = server.arg("info");
  updateOLED();
  server.sendHeader("Location", "/");
  server.send(303);
}

void handleLed() {
  if (server.hasArg("state")) {
    lumiereActive = (server.arg("state") == "1");
    digitalWrite(pinEclairage, lumiereActive ? HIGH : LOW);
  }
  server.sendHeader("Location", "/");
  server.send(303);
}

void setup() {
  pinMode(pinEclairage, OUTPUT);
  digitalWrite(pinEclairage, HIGH);

  Wire.begin(21, 22);
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  updateOLED();

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);

  server.on("/", handleRoot);
  server.on("/update", handleUpdate);
  server.on("/led", handleLed);
  server.begin();
}

void loop() {
  server.handleClient();
}
```

---

## 🗺️ Évolutions prévues (Roadmap)

* [ ] Ajout de la gestion de 2 quais indépendants (`0x3C` et `0x3D`).
* [ ] Déclenchement automatique du message *"Train à quai"* via capteur à effet Hall sous voie LEGO.
* [ ] Ajout d'un mode variation PWM pour simuler l'allumage progressif des néons de la station.

---

## 📄 Licence

Libre d'utilisation et de modification pour vos réseaux ferroviaires LEGO.
