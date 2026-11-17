Welcome to the LEGOnESP32 wiki!

# 🚇🎬 LEGO® City Wireless — Éclairage & Affichages Dynamiques (ESP32)


> **Donnez vie à votre ville LEGO® grâce à une gestion sans fil de l'éclairage et des écrans miniatures calibrés aux cotes exactes des briques d'origine.**

Conçu pour les passionnés de **Trains LEGO®** et de **bâtiments Modulars (32×32)**, ce projet open-source transforme un simple microcontrôleur **ESP32** en un centre de contrôle Wi-Fi invisible. Sans jamais percer ni coller vos pièces, il permet de piloter l'ambiance lumineuse de votre réseau et d'animer des afficheurs haute précision cachés au cœur de vos constructions.

---

### 🌟 Ce que ce dépôt propose

* **💡 Éclairage Intelligent & Sans Fil :** Pilotez l'éclairage de vos quais de métro, tunnels et bâtiments depuis votre smartphone via une interface web locale (compatible mode Point d'Accès pour les expositions sans connexion internet).
* **🖥️ 4 Formats d'Écrans Calibrés aux Pièces LEGO® :**
  * **Quais de métro (`Tile 2×4`, réf. 87079) :** Bandeaux d'information voyageurs (SIEL) sur micro-écran **OLED 0,91"**.
  * **Hall de gare (`Tile 6×6`, réf. 6881) :** Tableau d'arrivées et de départs façon papier électronique sur écran **e-Ink 1,54"**.
  * **Vitrines du Palace Cinema 10232 (`Cadre 1×4×6` + vitre `57895`) :** Défilement d'affiches de films LEGO® rétroéclairées sur écran **TFT IPS 2,0"**.
  * **Panneau de toit du Grand Emporium 10211 (`Tile 8×16`, réf. 90498) :** Panneau publicitaire géant en couleur sur écran **TFT 4,3"**.
* **🚆 Automatisation Ferroviaire :** Détection magnétique du passage des rames sous les rails (capteur à effet Hall) pour déclencher automatiquement les annonces *"Train à quai"* sur les panneaux.

---

### 🧭 Explorer la Documentation

* 📖 **[Guide Technique des Affichages (`docs/GUIDE_AFFICHAGES.md`)](docs/GUIDE_AFFICHAGES.md)** — Cotes comparées (tenons vs PCB), astuces de montage *SNOT*, brochage I2C/SPI et bilan électrique.
* ⚙️ **[Firmware Modulaire ESP32 (`firmware/`)](firmware/)** — Code Arduino prêt à flasher avec activation à la carte de vos écrans via `config.h`.
* 🖼️ **[Outil de Conversion d'Affiches (`tools/convert_posters.py`)](tools/convert_posters.py)** — Script Python pour redimensionner automatiquement vos visuels LEGO® aux formats `240×320` et `480×272`.
