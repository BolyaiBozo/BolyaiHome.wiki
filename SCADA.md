# Felügyelet és Vezérlés (SCADA & HMI) 🖥️

A **SCADA** (*Supervisory Control and Data Acquisition*) rendszerek feladata az ipari és épületautomatizálási folyamatok valós idejű monitorozása, a beérkező adatok vizuális megjelenítése és a közvetlen beavatkozás (vezérlés) biztosítása. 

A **BolyaiHome** projektben a SCADA réteg két egymást kiegészítő szinten valósul meg:
1. **Webes / Hálózati Dashboard (Node-RED):** Távoli, böngészőből vagy tabletről (iPad) elérhető teljes körű felügyeleti és diagnosztikai felület.
2. **Helyi Érintőkijelzős HMI (Nextion):** Falra szerelhető, önálló grafikus processzorral szerelt dedikált kezelőpult közvetlen fizikai hozzáféréshez.

A **SCADA** (*Supervisory Control and Data Acquisition*) rendszerek feladata az ipari és épületautomatizálási folyamatok valós idejű monitorozása, a beérkező adatok vizuális megjelenítése és a közvetlen beavatkozás (vezérlés) biztosítása.

A **BolyaiHome** projektben a SCADA és vizualizációs réteg három egymást kiegészítő szinten valósul meg:

1. **[Webes / Hálózati Dashboard (Node-RED)](#1-webes-hmi-node-red-dashboard):** Távoli, böngészőből vagy tabletről (iPad) elérhető teljes körű felügyeleti és diagnosztikai felület.
2. **[Helyi Érintőkijelzős HMI (Nextion)](#2-helyi-kezelőpult-nextion-35-hmi):** Falra szerelhető, önálló grafikus processzorral szerelt dedikált kezelőpult közvetlen fizikai hozzáféréshez és beavatkozáshoz.
3. **[Környezeti Információs Felület (SmartMirror)](#3-információs-felület-okostükör-smartmirror):** Diszkrét, lakótérbe integrált okostükör-megjelenítő, amely passzív információs csatornaként közvetíti a helyi telemetriai adatokat, környezeti állapotokat, naptárat és az időjárási áttekintést anélkül, hogy manuális kezelést igényelne.

---

## 🌐 1. Webes HMI: Node-RED Dashboard

A Node-RED beépített műszerfala a dedikált Wi-Fi hálózaton keresztül érhető el tetszőleges kliensről. A struktúra két fő nézetre tagozódik:

* **Főoldal (Kezelői felület):** A napi használathoz szükséges funkciók összessége: helyiségek állapota, világítási körök kapcsolása, ajtónyitás, élő szenzoradatok és eseményértesítések.
* **Beállítások & SPM Diagnosztika:** Dedikált felület az erősáramú energiamenedzsmenthez. Itt követhetők nyomon a Sonoff SPM mérőegységeinek fázisonkénti és csatornánkénti feszültség-, áram-, pillanatnyi teljesítmény- és kumulált fogyasztási értékei, valamint a határértékek paraméterezése.

### Rendszerképek

![Node-RED Dashboard Áttekintés](../raw/main/nodered/BolyaiHome_NodeRed-Dashboard-Home.png)  
*1. ábra: A Node-RED Dashboard kezelői főoldala*

![Node-RED SPM Teljesítménymérő Felület](../raw/main/nodered/BolyaiHome_NodeRed-Dashboard-Config.png)  
*2. ábra: Részletes SPM energiamonitorozó és beállító felület*

![Node-RED Rendszerdiagnosztika](../raw/main/nodered/BolyaiHome_NodeRed-Dashboard-Set.png)  
*3. ábra: Beállítások és periféria-felügyeleti nézet*

---

## 📟 2. Helyi Kezelőpult: Nextion 3.5" HMI

A fali kezelőfelületet egy **Nextion 3.5" intelligens TFT rezisztív érintőkijelző** valósítja meg, amely közvetlen kétirányú soros vonali (UART/Serial) kapcsolaton kommunikál a Raspberry Pi központtal.

### A Nextion koncepció és tervezőkörnyezet
A hagyományos kijelzőkkel ellentétben a Nextion saját fedélzeti mikrokontrollerrel, memóriával és grafikus vezérlővel rendelkezik. A képernyő elrendezését, a grafikai elemeket, betűtípusokat és az érintési logikát a gyártó saját grafikus fejlesztőkörnyezetében (**Nextion Editor**) kell megtervezni és lefordítani (`.tft` bináris). A központi vezérlőnek (Raspberry Pi) így nem kell pixeleket rajzolnia: csupán rövid szöveges utasításokat és változóértékeket küld soros porton, minimális terhelést róva a központi processzorra.

### LCARS / Star Trek Design Koncepció
A kezelőfelület a Star Trek univerzumból jól ismert **LCARS** (*Library Computer Access / Retrieval System*) stílusra épül. A jellegzetes lekerekített keretek, a kontrasztos narancs, sárga, lila és fekete színvilág nemcsak vizuálisan teszi látványossá a demonstrációs panelt a bemutatókon, hanem rendkívül gyorsan áttekinthető, funkcionális csoportosítást is biztosít.

> ℹ️ **Fejlesztési állapot:**  
> A projekt jelenleg funkcionálisan demonstrálható, stabil bemutató állapotban van, de nem tekinthető 100%-ig késznek. A felületek alapstruktúrája kész, a háttérfolyamatok és egyes alrendszerek integrációja folyamatosan bővül.

---

### A Nextion kezelőfelület oldalai (5 Nézet)

A képernyő **bal oldali sávjában egy állandó navigációs menü** található, amellyel bármikor közvetlenül válthatunk az 5 funkcionális képernyő között:

#### 1. Főoldal (Home)
Az otthon általános klíma- és környezeti áttekintése.
* **Középen:** Termosztát modul: mutatja a mért belső hőmérsékletet, a relatív páratartalmat, valamint a kívánt célértéket.
* **Jobb oldalon:** Külső időjárás-szerverről származó adatok (aktuális időjárási ikonok, hőmérséklet és előrejelzés).
* **Szélső jobb sáv:** Állapotjelző a lakás nyílászáróiról (ablakok, bejárati ajtó nyitott/zárt státusza).

![Nextion Kezdőlap](../raw/main/nextion/page0-home-prev.png)  
*4. ábra: Home – Klíma, külső időjárás és nyílászáró-felügyelet*

---

#### 2. Világítás (Lighting)
A közvetlenül vezérelt világítási körök dedikált panelje.
* **Középen:** Az **iLamp** RGB LED reflektor színkeverése és fényerőszabályozása.
* **Jobb oldalon:** A 3 független fehér LED csatorna külön-külön vezérelhető csúszkákkal/kapcsolókkal.
* **Gyorsgombok / Fényképek:** Előre definiált világítási képek egygombos aktiválása. Az RGB felület **4 egyéni színállás elmentésére képes**.
  > ⚠️ *Megjegyzés:* Mivel ez a Nextion hardververzió nem tartalmaz háttérelemet (RTC/Battery backup), áramtalanítás esetén a mentett egyéni színek törlődnek, és a rendszer az alapértelmezett beállításokkal indul újra.

![Nextion Világítás](../raw/main/nextion/page1-lights-prev.png)  
*5. ábra: Lighting – RGB reflektor és fehér LED csatornák kezelése*

---

#### 3. Kert és Növények (Plants)
A beltéri és kültéri növénygondozás felügyeleti oldala.
* **Középen:** Az Arteco talajszonda és a környezeti érzékelők mért paraméterei (nedvességtartalom, talajhőmérséklet) grafikus trendvonalon (chart) ábrázolva.
* **Bal oldalon:** Az automata öntözőrendszer manuális és programozott felülbírálása, szelepek indítása.

![Nextion Növények](../raw/main/nextion/page2-plants-prev.png)  
*6. ábra: Plants – Talajnedvesség-diagram és öntözésvezérlés*

---

#### 4. Energia és Fogyasztás (Power)
A 230V-os erősáramú elosztó közvetlen felügyelete a kalapsínes **Sonoff SPM** mérőegységből érkező adatok alapján.
* Valós idejű feszültség, áram és pillanatnyi teljesítményfogyasztás megjelenítése.
* Az SPM-4Relay kimeneti csatornáinak közvetlen kézi lekapcsolása és engedélyezése biztonsági vagy energiatakarékossági okokból.

![Nextion Energia](../raw/main/nextion/page3-power-prev.png)  
*7. ábra: Power – SPM energiamonitor és csatornakapcsolók*

---

#### 5. Biztonság és Rendszerbeállítások (Security & Settings)
A beléptetés és az épületvédelmi szintek központi felülete.
* **Biztonsági kapuvezérlés:** Megfelelő jogosultsági szint (PIN-kód vagy sikeres RFID azonosítás) esetén engedélyezi a motoros zár, illetve a kapuk távoli nyitását.
* **Működési mód választó:** A ház aktuális profiljának azonnali átkapcsolása és jelzése:
  * `Otthon` (Home)
  * `Éjszakai` (Night)
  * `Távol` (Away)
* **Pánikgomb:** Azonnali riasztási szekvenciát indító dedikált funkció (fények villogtatása, szirénaindítás, értesítések kiküldése).

![Nextion Biztonság](../raw/main/nextion/page4-sets-prev.png)  
*8. ábra: Security – Beléptetésvezérlés, üzemmódok és pánik funkció*

---

## 🪞 3. Információs Felület: Okostükör (SmartMirror)

A klasszikus SCADA és diszpécseri kezelőfelületeken túl a **BolyaiHome** rendszer része egy diszkrét, lakókörnyezetbe szervesen illeszkedő vizuális információs csatorna: az **Okostükör** modul.

### Az Okostükör koncepció
Az eredeti okostükör elgondolás lényege egy féligáteresztő tükör (spy mirror vagy detektívtükör) és egy mögé épített, nagy kontrasztú kijelző párosítása. A felület kikapcsolt pixelei teljesen feketék maradnak – így ott a felület hagyományos fali tükörként veri vissza a fényt –, míg a fehér vagy világos grafikai elemek átvilágítanak az üvegen. A koncepció célja, hogy a lakásban élők anélkül jussanak hozzá a legfontosabb napi információkhoz és lakásállapotokhoz a reggeli készülődés közben, hogy telefont vagy fizikai gombokat kellene nyomkodniuk.

Ebben a projektben a megjelenítő egy teljesen reszponzív, tiszta webes felület, amelyet a központi Raspberry Pi 5-ön futó Node-RED belső webszervere (`httpStatic`) szolgál ki közvetlenül a helyi hálózaton.

---

### A felület felépítése (5 Fő Modul)

A képernyő strukturáltan, öt funkcionális blokkra tagolódik:

#### 1. 📅 Naptár és Idő (Kalendárium)
* Pontos digitális időkijelzés (óra, perc, másodperc).
* Aktuális dátum és nap neve.
* Hagyományos magyar névnapok automatikus napi kiírása.

#### 2. ⛅ Időjárás és Előrejelzés
* Helyi, valós idejű időjárási adatok (pillanatnyi hőmérséklet, ikonok, páratartalom, szélsebesség).
* Időjárás-előrejelzés 2–3 napra előretekintve. 
> *Megjegyzés:* Mivel a webes elrendezés dinamikusan méretezhető (reszponzív), a kijelző felbontásától és tájolásától függően annyi előrejelzési nap jelenik meg, amennyi a rendelkezésre álló sávban kényelmesen elfér.

#### 3. 🧩 Egyéni HTML Blokk – Szenzorok és Telemetria
Szabadon konfigurálható beágyazási terület, ahová a felhasználó tetszőleges HTML/JS kódot illeszthet. A BolyaiHome projektben ide integrálódik a Node-RED-del szinkronizált valós idejű mérési adatfolyam:
* Beltéri belső hőmérséklet és relatív páratartalom.
* Külső mért hőmérséklet.
* Pillanatnyi villamosenergia-fogyasztás (az SPM energiamérőből származó összegzett aktuális terhelés).

#### 4. 📝 Határidőnapló és Események
* A háztartás és az oktatási demonstráció közelgő eseményeinek, teendőinek és riasztásainak listája.
* Az adatokat nem felhős naptárakból, hanem közvetlenül a helyi **MariaDB** adatbázisból kérdezi le és frissíti, így teljes offline autonómiát élvez.

#### 5. 🖼️ Okos Képkeret (Smart Photo Frame)
* Diszkrét kép- és grafikamegjelenítő modul.
* Előre feltöltött képek, iskolai infografikák vagy családi fotók diavetítése üresjárati időszakokban.

![SmartMirorr](../raw/main/mirror/mirorr.png)  
*9. ábra: Okostükör - SmartMirror*

---

[⬅️ Vissza a kezdőlapra](Home) | [Tovább az IoT Hálózathoz ➡️](IoT-Network)