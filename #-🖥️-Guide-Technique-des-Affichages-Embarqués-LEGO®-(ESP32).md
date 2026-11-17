

Ce document détaille l'intégration mécanique, le câblage électrique et le rendu visuel des quatre modules d'affichage calibrés pour les pièces et bâtiments **LEGO® Modulars** et **Trains LEGO®**.

---

## 1. Synthèse Comparative & Cotes LEGO®

| Zone Maquette | Pièce / Set LEGO® Cible | Cotes LEGO® (L × H) | Écran Recommandé | Résolution & Tech | Cotes Module PCB (L × H) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bandeau de quai métro (SIEL)** | **Tile 2×4** (réf. `87079`) | 31,8 × 15,8 mm | **OLED 0,91"** (`SSD1306`) | 128 × 32 px (Monochrome) | 38,0 × 12,0 mm *(dalle : 22,4 × 5,6 mm)* |
| **Tableau horaires hall / quai** | **Tile 6×6** (réf. `6881`) | 47,8 × 47,8 mm | **e-Ink 1,54"** (`Waveshare`) | 200 × 200 px (Papier élec.) | 48,0 × 33,0 mm *(dalle : 27,6 × 27,6 mm)* |
| **Vitrine affiche de film** | **Cadre 1×4×6** (`60596`) + **Vitre** (`57895`) — *Palace Cinema 10232* | 25,4 × 50,8 mm *(ouverture : 24 × 49 mm)* | **TFT IPS 2,0"** (`ST7789`) | 240 × 320 px (262K couleurs) | 35,0 × 58,0 mm *(dalle : 30,6 × 40,8 mm)* |
| **Panneau publicitaire de toit** | **Tile 8×16** (réf. `90498`) — *Grand Emporium 10211* | 127,8 × 63,8 mm | **TFT Couleur 4,3"** (`ILI9488`) | 480 × 272 px (Couleur + SD) | 106,0 × 68,0 mm *(dalle : 95,0 × 53,8 mm)* |

---

## 2. Fiches Détaillées par Module

### 2.1. Bandeau de Quai Métro (SIEL) — Format `Tile 2×4`
* **Référence matérielle :** Module OLED 0,91" I2C (`SSD1306` — LED blanches, bleues ou jaunes).
* **Intégration mécanique (SNOT) :**
  * Dessoudez le connecteur mâle droit (4 broches) et soudez directement 4 fils souples **AWG 30** à plat au dos du PCB pour réduire l'épaisseur totale à **2,6 mm** (moins d'une *Plate* LEGO).
  * Encastrez l'écran entre deux briques avec tenons latéraux (*Brick 1×2 with Studs on Side*, réf. `11211`). Les 6 mm de PCB dépassant en largeur se dissimulent dans un pilier de quai.
* **Aperçu de l'interface (128 × 32 px) :**
```text
┌────────────────────────────────────────────────────────┐
│ M1  LA DEFENSE                                  [12:42]│
├────────────────────────────────────────────────────────┤
│ Prochain train : 1 min             Suivant : 4 min     │
└────────────────────────────────────────────────────────┘
```

---

### 2.2. Tableau d'Arrivées / Départs — Format `Tile 6×6`
* **Référence matérielle :** Module e-Ink 1,54" SPI (`200 × 200 px`, version Noir/Blanc ou Tricolore Noir/Blanc/Rouge).
* **Avantages :** Rendu mat identique à une pièce sérigraphiée LEGO, lisibilité parfaite sous les projecteurs d'exposition et conservation permanente de l'image hors tension (`0 mA` au repos).
* **Intégration mécanique :**
  * La dalle active (`27,6 × 27,6 mm`) correspond à environ `3,5 × 3,5 tenons`.
  * Reconstituez une surface lisse de `6×6` autour de la zone active à l'aide de *Tiles 1×6* (haut/bas) et *Tiles 1×4* (gauche/droite).
* **Aperçu de l'interface (200 × 200 px) :**
```text
┌──────────────────────────────────────────┐
│ █████████████  ARRIVEES  ███████████████ │
├───────┬─────────────────────┬─────┬──────┤
│ LIGNE │ DIRECTION           │ Q.  │ MIN  │
├───────┼─────────────────────┼─────┼──────┤
│ [M1]  │ LA DEFENSE          │  1  │  1m  │
│ [M1]  │ CH. DE VINCENNES    │  2  │  3m  │
│ [M4]  │ PTE DE CLIGNANCOURT │  1  │  5m  │
│ [M14] │ SAINT-LAZARE        │  2  │  8m  │
└───────┴─────────────────────┴─────┴──────┘
```

---

### 2.3. Vitrine Affiche de Cinéma — Format `Cadre 1×4×6` (*Set 10232*)
* **Référence matérielle :** Écran TFT IPS 2,0" SPI (`ST7789`, `240 × 320 px`, orientation portrait).
* **Intégration mécanique :**
  * Conservez la vitre transparente d'origine (`réf. 57895`) clipsée à l'avant du cadre de porte (`réf. 60596`) pour protéger l'écran et reproduire le reflet vitré.
  * Bloquez l'écran TFT immédiatement derrière la vitre dans l'épaisseur du mur intérieur du hall d'entrée.
* **Gestion des affiches :**
  * Format cible : **240 × 320 px** (JPEG compressé à 85 %, poids ~20 Ko/affiche).
  * La mémoire Flash interne de l'ESP32 (partition `LittleFS` de 1,5 Mo) stocke **40 à 60 affiches** sans lecteur SD externe.
* **Multi-vitrines (3 affiches simultanées) :** Partagez le bus SPI (`MOSI`, `SCK`, `DC`, `RST`) et attribuez une broche `CS` distincte par vitrine (`GPIO 19`, `GPIO 27`, `GPIO 32`).

---

### 2.4. Panneau Publicitaire de Toit — Format `Tile 8×16` (*Set 10211*)
* **Référence matérielle :** Écran TFT Couleur 4,3" SPI (`480 × 272 px`) avec lecteur de carte microSD intégré.
* **Intégration mécanique :**
  * Remplace la *Tile 8×16* noire d'origine (`réf. 90498`) sur la structure métallique du toit du *Grand Emporium*.
  * Retirez la rangée inférieure de *Tiles* de bordure pour absorber les 4 mm de hauteur supplémentaire du PCB (`68 mm` vs `63,8 mm`) et ajoutez deux colonnes latérales de *Tiles 1×8* pour combler la largeur (`106 mm` vs `127,8 mm`).
  * Faites transiter la nappe de fils **AWG 30** par la verrière centrale du toit jusqu'au dernier étage où est dissimulé l'ESP32.

---

## 3. Plan de Brochage & Bus de Communication

### Bus I2C (Quais de métro OLED)

| Signal | Broche ESP32 | Notes |
| :--- | :---: | :--- |
| **VCC** | `3V3` | Alimentation 3,3V |
| **GND** | `GND` | Masse commune |
| **SDA** | `GPIO 21` | Données I2C |
| **SCL** | `GPIO 22` | Horloge I2C |
| *Adresses* | `0x3C` / `0x3D` | Déplacer la résistance SMD au dos du 2ᵉ écran pour gérer 2 quais |

### Bus SPI Partagé (e-Ink, TFT 2,0" et TFT 4,3")

| Signal | Broche ESP32 | Modules concernés |
| :--- | :---: | :--- |
| **MOSI (DIN)** | `GPIO 23` | Tous les écrans SPI + lecteur SD |
| **SCK (CLK)** | `GPIO 18` | Tous les écrans SPI + lecteur SD |
| **MISO** | `GPIO 19` | Uniquement si lecture carte SD utilisée |
| **DC (RS)** | `GPIO 17` | Tous les écrans SPI |
| **RST** | `GPIO 16` | Tous les écrans SPI |
| **CS (e-Ink 1,54")** | `GPIO 5` | Sélection tableau horaires |
| **BUSY (e-Ink 1,54")** | `GPIO 4` | État d'occupation e-Ink |
| **CS (TFT 2,0")** | `GPIO 27` | Sélection vitrine cinéma |
| **BLK (TFT 2,0")** | `GPIO 25` | Contrôle rétroéclairage PWM |
| **CS (TFT 4,3")** | `GPIO 26` | Sélection panneau toit 10211 |
| **SD_CS (TFT 4,3")** | `GPIO 15` | Sélection carte microSD affiches |

---

## 4. Bilan Électrique & Dimensionnement Alimentation

| Composant | Tension | Courant Moyen | Courant Pic |
| :--- | :---: | :---: | :---: |
| **ESP32 (Wi-Fi actif)** | `3,3V` | 120 mA | 240 mA |
| **OLED 0,91" (128×32)** | `3,3V` | 15 mA | 25 mA |
| **e-Ink 1,54" (200×200)** | `3,3V` | **0 mA** | 26 mA *(2 s lors du rafraîchissement)* |
| **TFT IPS 2,0" (240×320)** | `3,3V` | 45 mA | 70 mA *(rétroéclairage 100 %)* |
| **TFT Couleur 4,3" (480×272)** | `5,0V` | 140 mA | 220 mA *(rétroéclairage 100 %)* |
| **Éclairage Station (10 LED)** | `3,3V` | 100 mA | 150 mA |

> ⚠️ **Recommandation d'alimentation :** Le régulateur `3V3` intégré de la carte ESP32 est limité à **500 mA**. Si vous utilisez simultanément l'écran 4,3", plusieurs écrans 2,0" et l'éclairage LED, alimentez l'ensemble via un bloc secteur **5V / 2A** et raccordez le `VCC` de l'écran 4,3" directement sur le rail **5V** (`VIN`).
