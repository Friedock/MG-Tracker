# MG Klachten Tracker (PWA)

Een vlijmscherpe, privacyvriendelijke web-app (Progressive Web App) om dagelijks symptomen en medicatiemomenten bij te houden voor **Myasthenia Gravis** (MG). Speciaal ontworpen om patronen rondom het verloop van spierzwakte en het effect van Mestinon (pyridostigmine) inzichtelijk te maken voor consulten met de neuroloog of het expertisecentrum.

## Functionaliteiten
* **Slimme Score-overname:** Kopieert bij een nieuw meetmoment automatisch de data van exact hetzelfde moment van de vorige dag (bijv. *Ochtend vóór Mestinon* naar *Ochtend vóór Mestinon*). Dit bespaart dagelijks invoerwerk.
* **Mestinon-dosering & Timing:** Berekent automatisch de exacte verstreken tijd sinds de laatst geregistreerde inname.
* **Georganiseerde Categorieën:** Klachten zijn overzichtelijk gegroepeerd per spiergroep (Ogen, Bulbar, Ademhaling, Ledematen, Energie).
* **Medisch Dossier Export:** Genereert met één klik een kant-en-klare PDF-samenvatting met grafieken en gemiddelden om direct te delen met artsen.
* **100% Privacy:** Alle data wordt uitsluitend lokaal in de browser van het eigen apparaat opgeslagen (`localStorage`). Er worden geen gegevens naar externe servers verstuurd.

## Installeren op Mobiel (PWA)
Omdat deze app is geconfigureerd als een Progressive Web App, kun je hem als volwaardige applicatie op het startscherm van je telefoon zetten:

* **iPhone (Safari):** Open de live URL, druk onderaan op de **Deel-knop** (vierkantje met pijltje omhoog) en kies **Zet op beginscherm**.
* **Android (Chrome):** Open de live URL, druk rechtsboven op de drie puntjes en kies **App installeren** of **Toevoegen aan startscherm**.

## 💾 Back-up & Dataveiligheid
Omdat de database volledig lokaal op je telefoon leeft, is het verstandig om regelmatig via het tabblad **"Export & import"** een JSON-back-up te downloaden. Mocht je je browsergeschiedenis wissen of een nieuwe telefoon krijgen, dan kun je dit bestand daar eenvoudig weer importeren om je geschiedenis te herstellen.
