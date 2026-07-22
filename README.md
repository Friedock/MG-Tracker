# 👁️ MG Klachten Tracker (PWA)

Een vlijmscherpe, privacy-vriendelijke web-app (Progressive Web App) om dagelijks symptomen, spierzwakte en medicatiemomenten bij te houden voor **Myasthenia Gravis** (MG). Speciaal ontworpen om patronen rondom het verloop van spierzwakte en het effect van Mestinon (pyridostigmine) inzichtelijk te maken voor consulten met de neuroloog of het expertisecentrum.

---

## ✨ Key Features & Functionaliteiten

### 🎯 Intuïtieve & Medisch Correcte Scoreschaal
* **Spierzwakte & Klachten (1–10):** Voor alle fysieke spiergroepen (Ogen, Spraak, Slikken, Nek, Ledematen) geldt: **1 = geen/nauwelijks zwakte**, **10 = ernstige zwakte / verlamming**.
* **Energie & Concentratie (1–10):** Voor vitaliteit is de schaal intuïtief omgedraaid: **1 = leeg / afwezig**, **10 = uitstekend / vlijmscherp**.

### 🏋️ Sport & Fysio Logboek
* Speciaal invoerveld om na een gecontroleerde training of fysio-sessie een cijfer (1-10) te geven aan het verloop van de oefeningen.
* Helpt bij het monitoren van de belastbaarheid en het effect van voldoende rustintervallen (bijv. 2-3 minuten pauze tussen sets).

### ⚡ Slimme UX & Dosis-Calculatie
* **Slimme Score-overname:** Kopieert bij een nieuw meetmoment automatisch de data van exact hetzelfde moment van de vorige dag (bijv. *Ochtend vóór Mestinon* naar *Ochtend vóór Mestinon*).
* **Automatische Mestinon-timer:** Berekent automatisch de exacte verstreken tijd sinds de laatst geregistreerde inname.

### 📊 Dashboard & Medische Export
* **Gesplitste KPI's:** Maakt een strikt onderscheid tussen pure klachten (Vóór vs. Na Mestinon) en vitaliteit/energie.
* **Medisch Dossier Export:** Genereert met één klik een CSV-databestand of een printbare PDF-samenvatting inclusief vergelijkingstabellen voor de neuroloog.

---

## 🔒 Privacy & Databeheer
* **100% Lokaal:** Alle data wordt uitsluitend lokaal in de browser van je eigen apparaat opgeslagen (`localStorage`). Er worden **geen** gegevens naar externe servers of databases gestuurd.
* **Backward Compatibility:** Oude metingen met eerdere benamingen worden bij het inladen automatisch omgezet naar de nieuwste terminologie zonder gegevensverlies.

---

## 📱 Installeren op Mobiel (PWA)
Omdat deze app is geconfigureerd als een Progressive Web App, kun je hem als volwaardige applicatie op het startscherm van je telefoon zetten:

* **iPhone (Safari):** Open de live URL, druk onderaan op de **Deel-knop** (vierkantje met pijltje omhoog) en kies **Zet op beginscherm**.
* **Android (Chrome):** Open de live URL, druk rechtsboven op de drie puntjes en kies **App installeren** of **Toevoegen aan startscherm**.

---

## 💾 Back-up maken
Omdat de database lokaal in je browser leeft, is het verstandig om regelmatig via het tabblad **"Export & import"** een JSON-back-up te downloaden. Mocht je van telefoon wisselen of je browsergeschiedenis wissen, dan kun je dit bestand eenvoudig weer importeren.
