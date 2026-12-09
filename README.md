# 🧠 Okos Szótanuló App

Böngészőben futó, telepítést nem igénylő szókincsfejlesztő alkalmazás Google Sheet CSV-forrásból, többnyelvű felülettel (`HU`, `EN`, `DE`), súlyozott ismétléssel (`Okos Ismétlés`) és négy gyakorló móddal.

---

## ✨ Fő funkciók

* **Google Sheet CSV-integráció:** Publikált Google Sheet vagy közvetlen `.csv` link megadásával betölti a szópárokat (az `/edit` végződésű Google Sheets linkeket automatikusan `/export?format=csv` formátumra alakítja).
* **Egyedi szó tartomány (`Tól – Ig`):** Nagy szószedetekből tetszőleges sorszámtartomány (például `1000–2000`) választható ki gyakorláshoz.
* **Többnyelvű kezelőfelület (`locales/*.json`):** Az alkalmazás felülete váltható magyar (`hu`), angol (`en`) és német (`de`) nyelvre, a választás pedig a `localStorage`-ban megmarad.
* **Két tanulási mód:**
  * **Hagyományos (Sorban):** Haladás a kiválasztott tartományban.
  * **🎯 Okos Ismétlés (Újak elöl):** Súlyozás (`weight`) alapján gyakrabban hozza elő a nehezebb vagy frissen rontott szavakat; az érték a `localStorage` (`vocabWeights`) kulcsában mentődik.
* **Négy gyakorló fül:**
  1. **🃏 Kártya:** Kattintásra fordítható szókártya, okos módban *Nem tudtam* / *Tudtam* értékeléssel.
  2. **🎤 Kiejtés:** Beszédfelismerés (`SpeechRecognition` / `webkitSpeechRecognition`, `en-US`) segítségével ellenőrzi a kimondott angol szót.
  3. **🧩 Párosító:** 4 szavas csomagokban párosítja a hanggal kísért rejtett angol szavakat a magyar jelentésekkel.
  4. **🧠 Kvíz:** Feleletválasztós kvíz (4 opció), amely igyekszik azonos típusú (szó vs. kifejezés) zavaró opciókat adni.
* **Visszajelzés és hibabejelentés:** Tetszés-visszajelzés (`localStorage`), Google Analytics (`gtag`) és `dataLayer` eseménykövetés, valamint külső hibabejelentő űrlap.

---

## 📁 Ajánlott fájlstruktúra

```text
.
├── index.html          # Alkalmazás felülete, játéklogika és fordítási motor
├── README.md           # Ez a dokumentáció (repóban és az oldalon is megjeleníthető)
└── locales/
    ├── hu.json         # Magyar felületi szövegek
    ├── en.json         # Angol felületi szövegek
    └── de.json         # Német felületi szövegek
