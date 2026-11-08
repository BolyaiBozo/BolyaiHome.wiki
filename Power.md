**Power Management**
# Erősáramú Rendszer és Energiamenedzsment (Power) ⚡

A **BolyaiHome** létesítményfelügyeleti rendszerének egyik legkritikusabb eleme az erősáramú fogyasztók kontrollálása, valamint az energiafelhasználás valós idejű monitorozása. 

A korszerű okosotthonok és ipari létesítmények ma már nem pusztán passzív felhasználói a villamos energiának, hanem megújuló energiaforrások (pl. napelemes rendszerek, energiatárolók) révén maguk is aktív energiatermelőkké válhatnak. Ebben a demonstrációs projektben a visszatáplálással és termeléssel egyelőre nem foglalkozunk: a hangsúly a fogyasztói ágak intelligens felügyeletén, mérésén és terhelésfüggő kapcsolásán van.

---

## 🏗️ Topológia és Fogyasztói Ágak

Egy tipikus háztartási környezetben a csatornák feloszthatók a legfontosabb fogyasztói csoportok szerint:
* Dugaszolóaljzatok (általános dugaljak)
* Világítási hálózat
* Konyhai nagyfogyasztók (sütő, indukciós főzőlap)
* Nagy terhelésű háztartási gépek (pl. mosógép, szárítógép)

A beépített ipari szintű megoldás ugyanakkor túllép a lakossági méreteken: a moduláris felépítés és az eszköz nagy terhelhetősége révén ipari környezetben vagy irodaházakban is közvetlenül alkalmazható.

---

## 🎛️ Alkalmazott Hardver: Sonoff SPM (Smart Stackable Power Meter)

A kalapsínre (**DIN-rail**) szerelhető intelligens energiamérő és kapcsoló rendszer két fő komponensből áll: a kommunikációs központból és a relés mérőalegységekből.

* **Hivatalos gyártói termékoldal:** [Sonoff Smart Stackable Power Meter (SPM)](https://sonoff.tech/hu-hu/products/sonoff-smart-stackable-power-meter)
[SonOFF - SPM](https://sonoff.tech/hu-hu/blogs/hirek/get-started-quickly-now-you-can-control-spm-units-via-http-api?srsltid=AYCX9vKs5m3UCCL_8eXgGqgdjDychhd845o_PZafEmO0ekUSfnkMd5RW)

### 1. Sonoff SPM-Main (Központi egység)
* **Szerepe:** A teljes erősáramú alrendszer kommunikációs kapuja (Gateway), amely Wi-Fi és Ethernet kapcsolaton keresztül integrálódik a helyi hálózatba és a szerverhez.
* **Kapacitás:** Egyetlen **SPM-Main** központi egységhez legfeljebb **32 darab SPM-4Relay** mérő-kapcsoló alegység láncolható fel, ami elméletileg **128 független erősáramú csatorna** kezelését és mérését teszi lehetővé.
* **Helyi adatgyűjtés:** MicroSD kártya foglalattal rendelkezik a fogyasztási naplók hálózatfüggetlen, helyi tárolásához.

### 2. Sonoff SPM-4Relay (Alegység)
* **Csatornaszám:** Modulonként 4 független relés kimenet.
* **Kapcsolási és mérési teljesítmény:** Csatornánként akár **$240\,\text{V} \;@\; 20\,\text{A}$** (összesen $80\,\text{A}$ modulonként), így a nagy áramfelvételű fogyasztók közvetlen kapcsolására is alkalmas külső mágneskapcsoló nélkül.
* **Mérési paraméterek:** Valós idejű feszültség ($V$), áram ($A$), pillanatnyi teljesítmény ($W$) és kumulált energiafogyasztás ($kWh$) mérése minden egyes kimeneten.

### 3. Terepi Busz: RS-485 Modbus RTU
A központi **SPM-Main** és a relés **SPM-4Relay** modulok egymás között szabványos, ipari minőségű **RS-485 Modbus RTU** terepi buszon kommunikálnak. Ez a megoldás:
* Zavarvédett, robusztus adatátvitelt nyújt nagy elektromos zajjal járó kapcsolószekrényekben.
* Egyszerű, sorba fűzött (daisy-chain) vezetékezést tesz lehetővé a kalapsínen.

---

## ⚙️ Főbb Funkciók a Rendszerben

1. **Valós idejű telemetria:** Feszültség-, áram- és terhelési adatok folyamatos továbbítása a központi Raspberry Pi 5 felé MQTT protokollon keresztül.
2. **Kétirányú beavatkozás:** Az ágak távoli vagy automatikus le- és felkapcsolása a Node-RED logikák, a webes kezelőfelület vagy a Nextion HMI érintőkijelző felől.
3. **Túlterhelés-védelem (Overload Protection):** Hardveresen beállítható küszöbértékek (túláram, túlfeszültség, túlteljesítmény), amelyek átlépésekor az alegység a másodperc tört része alatt lekapcsolja az érintett kört, megelőzve a hálózat vagy a fogyasztó károsodását.
4. **Historikus fogyasztáselemzés:** A mért teljesítményértékek mentése a központi MariaDB adatbázisba, diagramok készítése és fogyasztási csúcsok detektálása céljából.

---

*A jelenlegi rendszerben a fogyasztókat 75W-os izzók reprezentálják.

[⬅️ Vissza a Kezdőlapra](Home) | [Tovább a Rendszerarchitektúrához ➡️](Architecture)