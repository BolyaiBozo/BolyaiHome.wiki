# Központi Vezérlőegység: Raspberry Pi 5 🍓

A **BolyaiHome** rendszer központja egy dedikált, beágyazott központi számítógépként funkcionáló Raspberry Pi 5. Ez a csomópont felel a heterogén hálózatok összefogásáért, az eseményvezérelt logikák futtatásáért, a folyamatos adatbázis-naplózásért és a helyi felügyeleti webszolgáltatások kiszolgálásáért.

---

## ⚙️ Hardver specifikáció

A bemutató panelen alkalmazott konfiguráció részletes műszaki paraméterei:

* **Modell:** Raspberry Pi 5 Model B (8 GB RAM verzió)
* **Processzor (SoC):** Broadcom BCM2712
* **Architektúra:** 64 bites ARM Cortex-A76 (ARMv8.2-A)
* **Processzormagok száma:** 4 fizikai mag
* **Órajel:** 2,4 GHz (dinamikus energiagazdálkodással)
* **Rendszermemória (RAM):** 8 GB LPDDR4X-4267 SDRAM
* **Neurális gyorsító / AI modul:** **Raspberry Pi AI HAT+** (beépített **Hailo-10H** NPU-val, akár 26 TOPS AI számítási kapacitás a helyi kép-, hang- és adatelemzéshez)
* **I/O & Belső interfészek:** 2× USB 3.0, 2× USB 2.0, Gigabit Ethernet, 2× 4-sávos MIPI CSI/DSI csatlakozó, PCIe 2.0 x1 interfész, 40-tűs szabványos GPIO sín

---

## 🐧 Operációs Rendszer

* **Disztribúció:** Raspberry Pi OS (Debian 12 "Bookworm" alapú, 64-bites rendszerkörnyezet)
* **Kernel:** 64-bit Linux kernel
* **Üzemmód:** Headless szerver üzemmód (SSH és VNC eléréssel, szükség esetén grafikus felülettel kiegészítve)

---

## 📦 Telepített szolgáltatások és szoftverkörnyezet

### 🔴 Node-RED
A rendszer eseményvezérelt vezérlőmotorja és integrációs gerince. Vizuális folyamatokon (flow) keresztül kapcsolja össze a szenzoradatokat, reléket, MQTT üzeneteket, adatbázis-műveleteket és a webes dashboardot.

> ⚙️ **Konfigurációs kiegészítés (Okostükör / Static Web):**  
> A projekt részeként a Node-RED beépített webszervere statikus fájlkiszolgálóként is működik. A `~/.node-red/settings.js` fájlban beállításra került a `httpStatic` elérési útvonal, így a helyi okostükör (MagicMirror) interfészének `index.html` kezdőlapja közvetlenül elérhető a Node-RED portján (pl. `http://192.168.1.101:1880/`).

---

### 📡 MQTT Broker (Eclipse Mosquitto)
Könnyűsúlyú, aszinkron pub/sub üzenetközvetítő kiszolgáló. Ez biztosítja a minimális késleltetésű adatcserét a Wi-Fi-s mikrovezérlők (ESP32, modulok), a ZigBee hálózat és a Node-RED között.

> ⚙️ **Konfigurációs kiegészítés:**  
> `/etc/mosquitto/conf.d/` alatt a helyi hálózati (`192.168.1.0/24`) autentikációs és jogosultsági szabályok meghatározása.

---

### 🐝 Zigbee2MQTT
Átjáró szolgáltatás, amely a csatlakoztatott ZigBee koordinátort kezeli. A beérkező ZigBee csomagokat (SNZB-04 ablaknyitás, SNZB-03 mozgás, gombok, Arteco szonda) emberi fogyasztásra alkalmas JSON formátumú MQTT topikokká alakítja és viszont. A koordinátor és a párosított eszközök kezeléséhez egy dedikált beépített webes felülettel (frontend) is rendelkezik.

> 🌐 **Webes felület:** `http://192.168.1.101:8080/`  
> ⚙️ **Konfigurációs kiegészítés:**  
> A `/opt/zigbee2mqtt/data/configuration.yaml` állományban a használt soros port (`port: /dev/ttyACM0`) és a webes felület engedélyezése található:
> ```yaml
> frontend:
>   port: 8080
> ```

---

### 🗄️ MariaDB
Robusztus relációs adatbázis-szerver (SQL). Felelős a mérési adatok (feszültség, áram, kWh az SPM-ből, talajnedvesség, állapotváltozások) perzisztens, strukturált naplózásáért, lehetővé téve a historikus lekérdezéseket és diagramrajzolást.

> ⚙️ **Konfigurációs kiegészítés:**  
> `bolyaihome` adatbázis, külön jogosultságokkal rendelkező IoT felhasználóval (`node_red_user`) és optimalizált táblákkal a telemetriához.

---

### 🌐 Apache2
Nagy teljesítményű HTTP webszerver, amely a rendszer helyi segédprogramjait, a phpMyAdmin felületet, valamint a beléptető rendszer adminisztrációs felületét szolgálja ki.

* **RFID Beléptető Rendszer Admin:** A webes felület, ahol az engedélyezett RFID kártyák/tagek, jogosultságok és a be/kilépési naplók közvetlenül böngészőből menedzselhetők (`http://192.168.1.101/admin/`).
* **phpMyAdmin elérés:** Az adatbázis közvetlen felügyelete a `http://192.168.1.101/phpmyadmin` címen.

> ⚙️ **Konfigurációs kiegészítés:**  
> Virtuális gazdagépek (VirtualHost) vagy Alias beállítások a `/etc/apache2/sites-available/` könyvtárban az `/admin/` gyökérkönyvtárának és PHP futtatási jogosultságainak konfigurálásához:
> ```apache
> Alias /admin /var/www/admin
> <Directory /var/www/admin>
>     Options Indexes FollowSymLinks
>     AllowOverride All
>     Require all granted
> </Directory>
> ```

---

### 🐘 phpMyAdmin
Webalapú grafikus adminisztrációs felület a MariaDB adatbázisokhoz. Lehetővé teszi a diákok számára az SQL táblák, rekordok, felhasználói jogok és tesztlekérdezések kényelmes, közvetlen kezelését a böngészőből (`http://192.168.1.101/phpmyadmin`).

---

[⬅️ Vissza a kezdőlapra](Home)