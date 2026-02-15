# Projektplanung: Akustische Prozessüberwachung für Trajektionsmischer (HS-Tumbler)

## Status: PHASE 1 - Anforderungsermittlung (Sparring-Modus)
**Letzte Aktualisierung:** 2026-02-15
**Sicherheit des Verständnisses:** ~40% (Frühphase)
**Ziel:** 96% Verständnissicherheit erreichen, dann optimalen Umsetzungs-Prompt erstellen

---

## 1. PROJEKTZIEL (Grobe Vision)

Entwicklung einer speziellen Elektronik für den Prozessbehälter des Trajektionsmischers (HS-Tumbler), die:
- **Akustische Signale** des Prozessguts direkt am Behälter erfasst
- **Weitere Messwerte** (Temperatur, Beschleunigungskräfte etc.) aufnimmt
- **Drahtlos** an eine Online-Auswerteeinheit überträgt
- Mittels **KI-Analyse** Prozessinformationen extrahiert
- Ggf. **direkt in die Prozesssteuerung eingreift** (Closed-Loop)
- Das **optimale Prozessergebnis** sicherstellt

---

## 2. RECHERCHE: Was ist ein Trajektionsmischer / HS-Tumbler?

### 2.1 Grundprinzip
- **Hersteller:** hs-tumbler GmbH, Quakenbrück
- **Erfinder:** Bernhard Hukelmann (Goldmedaille International FoodTec Award 2024)
- **Prinzip:** Kein Rührwerk! Der Prozessbehälter selbst wird auf präzisen 2D-Kurvenbahnen mit Hochgeschwindigkeit bewegt
- **Mechanismus:** Das Prozessgut wird durch Beschleunigung an die Wandung gedrückt, löst sich ab und wird von der gegenüberliegenden Wandung aufgefangen
- **Beschleunigungen:** Bis zu 25-50g (!)
- **Antrieb:** Zwei Motoren erzeugen die Trajektorie
- **Behälteranordnung:** 4 symmetrisch angeordnete Prozessbehälter (gleichen Schwingungen gegenseitig aus)

### 2.2 Produktvarianten
| Modell | Typ | Kapazität | Einsatz |
|--------|-----|-----------|---------|
| K1 | Kompakt | bis 4,5 kg | Forschung & Entwicklung, Handwerk |
| J4 | Industriell | 4x 17L Behälter, bis 7.200 kg/h | Industrielle Produktion |

### 2.3 Anwendungsbranchen
- Lebensmittel (Pflanzenprotein, Backwaren)
- Kosmetik (Zahnpasta etc.)
- Pharmazie
- Chemie
- Industrie (Keramikpulver etc.)
- Pastöse, pulverisierte und feste Materialien

### 2.4 Quellen
- https://www.hs-tumbler.com/Mischsysteme
- https://www.hs-tumbler.com/merkmale-vorteile
- https://www.hs-tumbler.com/Home_en/trajectory-mixing
- https://www.wigos.de/news/1551-hs-tumbler-erhaelt-goldmedaille-fuer-trajektionsmischer

---

## 3. WARUM AKUSTIK BESONDERS RELEVANT IST

Beim Trajektionsmischen entstehen charakteristische akustische Signaturen durch:
- **Aufprall** des Prozessguts auf die Behälterwandungen
- **Ablöse-Momente** (Prozessgut löst sich von der Wand)
- **Interne Reibung/Scherung** zwischen den Partikeln
- **Veränderung der Konsistenz** → Veränderung des Klangbildes über die Prozesszeit
- Diese Signale kodieren Informationen über: Mischgrad, Konsistenz, Homogenität, Fertigstellungsgrad

---

## 4. ARCHITEKTUR-SKIZZE (Vorläufig)

```
┌────────────────────────────────────────────────────────────────────────┐
│  TRAJEKTIONSMISCHER (HS-Tumbler)                                       │
│                                                                        │
│  ┌──────────┐  ┌──────────┐                                           │
│  │Behälter 1│  │Behälter 2│   • 4 symmetrische Prozessbehälter        │
│  └──────────┘  └──────────┘   • Bewegen sich auf 2D-Kurvenbahnen      │
│       ▲              ▲        • Keine Rührwerke                        │
│  ┌──────────┐  ┌──────────┐   • Bis zu 25-50g Beschleunigung          │
│  │Behälter 3│  │Behälter 4│   • Prozessgut prallt auf Wände           │
│  └──────────┘  └──────────┘                                            │
│       │                                                                │
│       ▼                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ELEKTRONIK-MODUL (zu entwickeln) - pro Behälter               │   │
│  │  • Mikrofon(e) / Körperschall-Sensor                           │   │
│  │  • Temperatursensor                                             │   │
│  │  • Beschleunigungssensor                                        │   │
│  │  • Mikrocontroller (Vorverarbeitung)                            │   │
│  │  • Funk-Modul (drahtlose Übertragung)                           │   │
│  │  • Energieversorgung (Akku? Energy Harvesting?)                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
                           │ wireless
                           ▼
┌────────────────────────────────────────────────────────────────────────┐
│  EMPFANGS- UND AUSWERTEEINHEIT                                         │
│  • Funkempfänger                                                       │
│  • Datenaufbereitung                                                   │
│  • KI-Modell (Inferenz)                                                │
│  • Dashboard / Visualisierung                                          │
│  • Schnittstelle zur Maschinensteuerung (SPS?)                         │
│  └───────────┬───────────────────────────────────────────────────┘     │
│              ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROZESSSTEUERUNG (Closed Loop)                                 │   │
│  │  • Motordrehzahl anpassen?                                      │   │
│  │  • Trajektorie ändern?                                          │   │
│  │  • Prozess stoppen?                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 5. OFFENE FRAGEN (Noch zu klären - nächste Sparring-Runde)

### 5.1 Kontext & Rolle
- [ ] Bist du Entwickler bei hs-tumbler, Kunde/Anwender, oder externer Partner?
- [ ] Für welche Maschinengröße? (K1? J4? Alle?)

### 5.2 Sensorik & Akustik
- [ ] Wo soll der Sensor sitzen? AM Behälter (bewegt sich mit 25-50g!) oder am Maschinenrahmen?
- [ ] Falls am Behälter: Wie soll die Elektronik die extremen Beschleunigungen überstehen?
- [ ] Welche Informationen sollen aus der Akustik gewonnen werden? (Mischgrad? Fertig? Klumpen? Lufteinschlüsse?)
- [ ] Welcher Frequenzbereich wird erwartet? (Hörbar? Ultraschall?)
- [ ] Mikrofon (Luftschall) oder Körperschallsensor (Piezo/MEMS)?

### 5.3 Weitere Sensoren
- [ ] Temperatur: Im Prozessgut oder am Behälter außen?
- [ ] Beschleunigung: Prozessüberwachung oder Maschinenüberwachung (Unwucht/Verschleiß)?
- [ ] Weitere Sensoren gewünscht? (Druck, Feuchtigkeit, Gewicht?)

### 5.4 Drahtlos-Übertragung
- [ ] Warum drahtlos? Weil der Behälter sich bewegt?
- [ ] Entfernung zur Empfangseinheit?
- [ ] Erforderliche Datenrate? (Akustik-Streaming = hohe Bandbreite!)
- [ ] Echtzeitanforderung? (Latenz < ? ms)

### 5.5 Umgebungsbedingungen
- [ ] Temperaturbereich der Umgebung?
- [ ] Ex-Schutz nötig? (ATEX?)
- [ ] IP-Schutzklasse? (Staub, Feuchtigkeit, Reinigung)
- [ ] Vibrationen/mechanische Belastung am Montageort?

### 5.6 Energieversorgung
- [ ] Akku (wie laden bei bewegtem Behälter?)
- [ ] Energy Harvesting aus der Vibration?
- [ ] Kabelgebunden (trotz Bewegung)?

### 5.7 KI-Analyse
- [ ] Soll das KI-Modell erst trainiert werden (Datensammlung nötig)?
- [ ] Gibt es bereits Erfahrungswerte / Daten?
- [ ] Edge-KI (auf dem Mikrocontroller) oder Cloud/Server?

### 5.8 Prozesssteuerung
- [ ] Was genau soll gesteuert werden? (Drehzahl? Trajektorie? Dauer? Stopp?)
- [ ] Existiert bereits eine SPS/Steuerung?
- [ ] Welche Schnittstellen hat die bestehende Steuerung?
- [ ] Autonomer Eingriff oder nur Empfehlung an Bediener?

### 5.9 Projektumfang
- [ ] Prototyp/Forschung oder Serienreife?
- [ ] Budget-Rahmen?
- [ ] Zeitrahmen?
- [ ] Regulatorische Anforderungen? (CE, Maschinenrichtlinie, Lebensmittelkontakt?)

---

## 6. GEPLANTE PROJEKTSTRUKTUR (Vorläufig)

Das Gesamtprojekt soll in folgende Teilaufgaben gegliedert werden:

### Phase A: Anforderungen & Spezifikation
1. Sparring-Dialog bis 96% Verständnissicherheit ← **HIER SIND WIR**
2. Lastenheft erstellen
3. Pflichtenheft erstellen

### Phase B: Hardware-Elektronik
1. Sensorauswahl & Evaluation
2. Schaltungsdesign
3. PCB-Layout
4. Gehäuse/Montagekonzept
5. Prototyp-Fertigung

### Phase C: Firmware / Embedded Software
1. Sensor-Datenerfassung
2. Vorverarbeitung (Filterung, FFT, Features)
3. Funk-Kommunikation
4. Energiemanagement

### Phase D: Auswerteeinheit / Software
1. Datenempfang & Speicherung
2. KI-Modell-Entwicklung (Training, Validierung)
3. Echtzeit-Inferenz
4. Dashboard/Visualisierung
5. Steuerungs-Schnittstelle

### Phase E: Integration & Test
1. System-Integration
2. Validierung am Mischer
3. Optimierung

### Phase F: Dokumentation
1. Technische Dokumentation
2. Benutzerhandbuch
3. Wartungshandbuch

---

## 7. KONVERSATIONSPROTOKOLL

### Sitzung 1 — 2026-02-15

**Nutzer-Eingabe (Zusammenfassung):**
> Möchte einen Sparringspartner, um das Vorhaben vollständig zu durchdringen.
> Ziel: Erstklassig strukturierter Prompt für die Gesamtumsetzung.
> Schritte: (1) Herausfinden was wirklich gewollt wird, (2) System mit Teilaufgaben,
> (3) Teilaufgaben angehen, (4) Zusammenführen, (5) Dokumentation + Handbuch.
>
> Hintergrund: Prozessgut im Prozessbehälter des Trajektionsmischers erzeugt
> akustische Signale entsprechend des Bearbeitungszustands. Diese sollen per
> eigens gebauter Elektronik erfasst, drahtlos übertragen und per KI analysiert
> werden - mit optionalem Eingriff in die Prozesssteuerung.
>
> Verweis auf https://www.hs-tumbler.com für Infos zum Mischer.

**Recherche durchgeführt:**
- Website hs-tumbler.com (direkt blockiert, über Websuche erschlossen)
- Funktionsprinzip, Varianten, Anwendungen dokumentiert (siehe Abschnitt 2)

**Gestellte Fragen (noch offen):**
- Alle Fragen aus Abschnitt 5 sind unbeantwortet
- Nächster Schritt: Nutzer beantwortet diese Fragen

**Nächste Aktion:**
→ Nutzer soll die offenen Fragen aus Abschnitt 5 beantworten
→ Dann: Vertiefung, Nachhaken, bis 96% erreicht sind
→ Dann: Finaler Umsetzungs-Prompt erstellen

---

*Dieses Dokument wird fortlaufend aktualisiert.*
