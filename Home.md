# A BolyaiHome Tudásbázisa

A **BolyaiHome** projekt a szakmai oktatásban tanított technológiák – köztük a Linux rendszeradminisztráció, Raspberry Pi alapú beágyazott rendszerek, Node-RED folyamatvezérlés és SQL adatbázis-kezelés – gyakorlati, valós környezetbeli alkalmazhatóságát demonstrálja.

Ez a wiki a rendszer teljes műszaki, szoftveres és hálózati dokumentációját tartalmazza.

---
# BolyaiHome – Rendszerarchitektúra és Bemutató Panel
[Rendszer](Rendszer)

A **BolyaiHome** bemutatófal egy működő okosotthon- és épületautomatizálási tesztkörnyezet, amely a gyakorlatban szemlélteti a heterogén hálózatok (Wi-Fi, ZigBee, Modbus, soros vonal), az ipari jellegű energiamenedzsment, valamint a helyi szerverkörnyezet integrációját.

![BolyaiHome](https://github.com/BolyaiBozo/BolyaiHome/blob/main/doc/BolyaiHome-system.webp)
---

## ⚡ 1. Erősáramú hálózat és energiamenedzsment (230 V) 
[Power](Power)

A 230 V-os hálózati betáplálást és felügyeletét egy moduláris **Sonoff SPM (Smart Power Meter)** rendszer látja el:

* **Sonoff SPM-Main:** A központi vezérlő és kommunikációs egység. Wi-Fi kapcsolaton keresztül integrálódik a helyi hálózatba, ami a vezérlés felé galvanikus leválasztást biztosít.
* **Sonoff SPM-4Relay:** A 4 csatornás kapcsoló- és mérőmodul. A Main egységgel belső, ipari **Modbus (RS-485)** buszon keresztül kommunikál.
  * Csatornánkénti funkciók: távoli ki/be kapcsolás, pillanatnyi feszültség (V), áram (A) és teljesítmény (W/kWh) mérése.
* **Fogyasztók:** A 4 relé kimenetére csatornánként 1-1 db **75 W-os izzó** kapcsolódik műterhelésként, valós idejű áram- és fogyasztásmérést biztosítva a SCADA és dashboard felületeken.

---

## 🧠 2. Központi vezérlés és szerverkörnyezet
[RasPi](RasPI)

A rendszer magját egy dedikált **Raspberry Pi 5** adja:

* **Hardver bővítmény:** **AI-2 HAT+ (Hailo-10)** gyorsítómodul, amely a jövőbeni helyi AI-funkciók (képelemzés, beszédfelismerés, anomáliadetektálás) hardveres alapját teremti meg.
* **Futó szolgáltatások és szoftverarchitektúra:**
  * **Node-RED:** Központi eseményvezérelt logikai és folyamatkezelő motor.
  * **MQTT Broker:** Aszinkron üzenetküldő központ az eszközök és folyamatok között.
  * **Zigbee2MQTT:** A ZigBee hálózati forgalom MQTT üzenetekké alakítása.
  * **MariaDB:** Relációs adatbázis a telemetriai adatok, események és állapotok perzisztens tárolásához.
  * **Apache2 & phpMyAdmin:** Webes adminisztrációs felület az adatbázis közvetlen menedzseléséhez.

---

## 🌐 3. Hálózati infrastruktúra és IP kiosztás

A bemutató panel egy független helyi Wi-Fi / RJ45 útválasztón keresztül üzemel (**SSID:** `BolyaiHome`).

### Hálózati szegmensek a vezérlőn
* **Wi-Fi (`wlan0` – `192.168.1.101`):** A dedikált IoT/okosotthon alhálózat elérése.
* **Ethernet (`eth0`):** Dedikált vonal a fejlesztői munkaállomás és/vagy külső internetkapcsolat számára.

### Statikus IP-címkiosztás (192.168.1.0/24)

| IP-cím | Eszköz megnevezése | Típus / Funkció |
| :--- | :--- | :--- |
| `192.168.1.1` | **Router (GW)** | Hálózati átjáró (BolyaiHome) |
| `192.168.1.101` | **Raspberry Pi 5** | Központi szerver & vezérlő (Wi-Fi) |
| `192.168.1.105` | **Sonoff SPM-Main** | 4 csatornás fogyasztásmérő központ |
| `192.168.1.120` | **iLamp** | Okosvilágítás vezérlőegység |
| `192.168.1.130` | **iDoor** | Intelligens bejáratkezelő modul |
| `192.168.1.140` | **ESP32 Camera** | Vezeték nélküli kamerás megfigyelőmodul |

---

## 📡 4. Szenzorhálózat és perifériák
[IoT](IoT)

### ZigBee alhálózat (Zigbee2MQTT integrációval)
* **Sonoff SNZB-04:** Ablaknyitás-érzékelő (Reed-relé)
* **Sonoff SNZB-03:** PIR mozgásérzékelő
* **Mi Button & Sonoff Button:** Vezeték nélküli eseményindító nyomógombok
* **Arteco ZS-SF00:** Talajnedvesség-, tápanyag- és hőmérséklet-szonda

### Soros vonali perifériák (Raspberry Pi USB2Serial)
* **BolyaiIoT vezérlőmodul:**
  * Kimenet: Valódi motoros ajtózár működtetése.
  * Bemenet: Az ajtózár végállás- és nyitásérzékelője.
* **Nextion 3.5" HMI TFT kijelző:**
  * Falra szerelhető, érintőképernyős helyi SCADA vezérlőterminál, valós idejű állapotkijelzéssel és direkt beavatkozási lehetőséggel.

---

## 5. Megjelenítés és HMI SCADA
[SCADA](SCADA)
* **Fali iPad terminál:** Dedikált megjelenítő, amely igény szerint a **Node-RED Dashboard** felületét vagy a projekt koncepciójához tartozó **Okostükör (MagicMirror)** interfészt jeleníti meg.

---

## 🚀 6. Nyitott bővítési pontok (Diákprojektek)
[Projects](Projects)

A panel moduláris felépítése szándékosan teret hagy az önálló hallgatói fejlesztéseknek és vizsgamunkáknak:

* **Valódi öntözőrendszer kiépítése:** Az Arteco talajszonda adatainak felhasználásával mágnesszelepek és szivattyúk automatikus vezérlése.
* **ESP32 környezeti levegőminőség-mérő:** $CO_2$-, VOC- és finompor- (PM2.5/PM10) érzékelő csomópont tervezése és integrálása MQTT-n.
* **AI-alapú videóelemzés:** Az ESP32-CAM képfolyamának valós idejű feldolgozása a Raspberry Pi 5 Hailo-10H neurális gyorsítóján (pl. arcfelismerés, behatolásérzékelés).
* **Motoros függönymozgató:** Helyi mikrokontrolleres léptetőmotoros modul beillesztése a fénymérési és napszaklogikákba.

*A projekthez kapcsolódó infografikák és szemléltető poszterek a tantermi és kiállítási bemutatókhoz a tároló `posters/` mappájában találhatók.*

*A projekt készítése AI (Gemini Pro) használatával készült, kifejezetten kísérleti, - tapasztalat szerzési célból.* 
