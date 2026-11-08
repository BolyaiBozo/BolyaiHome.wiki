# IoT Hálózat és Végberendezések 🌐

A **BolyaiHome** projekt perifériahálózata heterogén felépítésű: a vezeték nélküli alacsony fogyasztású érzékelőkhöz **ZigBee 3.0** protokollt, a nagyobb sávszélességet igénylő vagy hálózati táplálású eszközökhöz **Wi-Fi-t**, a dedikált vezérlőkhöz és kezelőfelületekhez pedig **soros vonali (USB2Serial)** kapcsolatot használ.

---

## 🐝 1. ZigBee Szenzorhálózat

A környezeti és biztonsági adatok gyűjtését dedikált, elemes és hálózati ZigBee eszközök végzik. 

* **ZigBee interfész / koordinátor:** **Sonoff Zigbee 3.0 USB Dongle Plus** (közvetlenül a Raspberry Pi 5 USB portjához csatlakoztatva).
* **Protokoll átjáró:** [Zigbee2MQTT](http://192.168.1.101:8080/), amely a ZigBee hálózati forgalmat szabványos JSON formátumú MQTT topikokká alakítja át.

### Csatlakoztatott szenzorok és eszközök
* **Sonoff SNZB-04:** Mágneses ablak- és ajtónyitás-érzékelő (Reed-relé).
* **Sonoff SNZB-03:** PIR passzív infravörös mozgásérzékelő.
* **Mi Wireless Switch & Sonoff Smart Button:** Vezeték nélküli konfigurálható eseményindító nyomógombok (egyszeres, kétszeres és hosszú gombnyomás kezelése).
* **Arteco ZS-SF00:** Talajszonda kerti környezet monitorozásához (talajnedvesség, vezetőképesség/tápanyagszint és hőmérséklet mérése).

### Zigbee2MQTT Adminisztrációs Felület
A ZigBee hálózat topológiája és a regisztrált eszközök listája közvetlenül a webes felületen felügyelhető:

![Zigbee2MQTT Főoldal](../raw/main/zigbee2mqtt/zigbee2mqtt_main.png)
*1. ábra: Zigbee2MQTT irányítópult és koordinátor állapot*

![Zigbee2MQTT Eszközök](../raw/main/zigbee2mqtt/zigbee2mqtt_devices.png)
*2. ábra: A párosított ZigBee eszközök listája a Zigbee2MQTT felületén*

---

## 📡 2. Wi-Fi IoT Modulok

A dedikált `BolyaiHome` Wi-Fi hálózatra kapcsolódó, önálló logikával felvértezett mikrovezérlős alegységek:

### 🚪 iDoor – Intelligens RFID Beléptető és Környezetérzékelő Modul
Önálló működésre képes intelligens ajtókezelő elektronika.
* **Részletes dokumentáció:** [iDoor Felhasználói Útmutató (PDF)](../blob/main/doc/RFIDBLOCK_felhasznaloi_utm.pdf)

**Főbb funkciók:**
* **Helyi autonóm döntéshozatal:** Akár 15 db RFID azonosítót képes közvetlenül a belső memóriájában tárolni; hálózati kapcsolat megszakadása esetén is önállóan kinyitja a csatlakoztatott zárat.
* **Master Tag menedzsment:** Az új RFID kártyák/tagek felprogramozása és törlése helyben, dedikált Mesterkártya segítségével történik.
* **Beépített ajtószenzor:** Saját bemenetén közvetlenül kezeli az ajtó fizikai nyitásérzékelőjét.
* **Környezeti mérések:** Integrált hőmérséklet- és páratartalom-érzékelő.
* **Szerverkommunikáció:** Minden egyes eseményről (érvényes belépés, elutasított kártya, ajtónyitás, riasztás, telemetria) állapot-táviratot (telegram) generál és küld a központi szerver (MQTT/Node-RED) felé.

---

### 💡 iLamp – Nagyáramú Intelligens LED Vezérlő
Dedikált PWM meghajtó világítási körök fokozatmentes fényerő- és színszabályozásához.
* **Részletes dokumentáció:** [iLamp Felhasználói Útmutató (PDF)](../blob/main/doc/iLamp_felhasznaloi_utm.pdf)

**Főbb funkciók:**
* **$2 \times 3$ csatornás PWM meghajtás:** Robusztus, csatornánként akár $60\,\text{V} \,@\, 40\,\text{A}$ terhelhetőségű teljesítmény-fokozat.
* **RGB LED reflektor ág (1. csoport):** 3 csatorna együttesen egy 3 W-os nagy fényerejű RGB LED reflektort hajt meg, hardveres színkeverést biztosítva.
* **Fehér LED zónák (2. csoport):** A fennmaradó 3 csatorna teljesen függetlenül hajt meg 1-1 különálló fehér LED fényforrást (hangulat-, olvasó- és fővilágítási körök).

---

### 📷 ESP32-CAM Képfeldolgozó Modul
Vezeték nélküli kameramodul, amely valós idejű videófolyamot közvetít az alhálózaton a központi vezérlő felé.
* **Projekt hivatkozás:** [ESP32-CAM Külső Projekt](https://github.com/espressif/esp32-camera) *(vagy a specifikus repó hivatkozása)*
* Feladata az ajtó környezetének képi felügyelete, illetve a képkockák átadása a Raspberry Pi 5 AI-2 HAT gyorsítójának (Hailo-10) jövőbeni arcfelismeréshez és behatolásdetektáláshoz.

---

## 🔌 3. Soros vonali perifériák (USB2Serial)

### 🎛️ Bolyai IoT Modul
A rendszer saját fejlesztésű, univerzális mikrovezérlős vezérlőkártyája:
* **Elérhetőség és forrásfájlok:** [BolyaiBozo/Bolyai_IoT GitHub repó](https://github.com/BolyaiBozo/Bolyai_IoT)
* **Aktuális feladata a bemutató panelen:**
  * **Motoros zár működtetése:** A kártyán található relé közvetlenül a tényleges motoros ajtózárat kapcsolja és vezérli.
  * **Végállás-felügyelet:** Digitális bemenetén fogadja és kezeli a zár fizikai végálláskapcsolóját/nyitásérzékelőjét.

---

### 🖥️ Nextion 3.5" HMI Kijelző
Falra szerelhető, intelligens TFT érintőkijelző, amely közvetlen soros vonali kapcsolaton kommunikál a Raspberry Pi-vel. (később wifi-s lesz)
* A rendszer dedikált, helyi **SCADA vezérlőpultjaként** üzemel (világítás, fűtés, zár és riasztási állapotok felügyelete).
* *Részletes felépítés, protokoll és változóleírás:* Lásd a [[SCADA]] oldalt.

---

[⬅️ Vissza a kezdőlapra](Home) | [Tovább a SCADA oldalra ➡️](SCADA)