# Motor Trip?

Persoonlijke motorkleding-adviseur voor dagelijks gebruik. Gebouwd als single HTML-file, geschikt voor GitHub Pages en iPhone Safari.

---

## Wat het doet

- Beantwoord een paar vragen over je rit (temperatuur, regen, type rit, vertrektijd, bagage)
- Genereert een persoonlijk kledingadvies op basis van jouw gear en de omstandigheden
- Altijd-mee lijst bovenaan (helm, rijbewijs, sleutels, telefoon etc.)
- Volledige gear-beheer — items toevoegen, bewerken, verwijderen
- Ritgeschiedenis — eerder ritten bekijken en herhalen
- Optiegroepen — thematische sets items activeren met één toggle (bijv. Picknick)

---

## Hoe te openen

```
https://melvinvanalem.github.io/motor-app/motor.html
```

Zet op beginscherm via Safari: deel-icoontje → Zet op beginscherm.

---

## Architectuur

Single HTML-file met vanilla JavaScript. Geen frameworks, geen build-stap.

### Schermen
```
motor.html
├── s-home       — startscherm met snelkoppelingen
├── s-setup      — vragenflow (temperatuur, regen, rittype etc.)
├── s-rec        — aanbeveling op basis van antwoorden
├── s-gear       — gear beheer (toevoegen, bewerken, filteren)
├── s-history    — ritgeschiedenis
└── s-settings   — vragen beheren, app resetten
```

### State
Alle data zit in één object `S` dat wordt opgeslagen in localStorage:

```javascript
S = {
  questions: [],   // vragen in de setup-flow
  gear: [],        // alle gear-items
  fixed: [],       // altijd-mee items
  history: [],     // opgeslagen ritten
  answers: {},     // antwoorden huidige rit
  qIdx: 0,         // huidige vraagindex
  gearFilter: 'all'
}
```

localStorage sleutel: `motorapp2`

---

## Gear-items

Elk gear-item heeft deze eigenschappen:

| Veld | Omschrijving |
|------|-------------|
| `id` | Unieke ID (bijv. `g1`) |
| `name` | Naam van het item |
| `category` | jas / laag / handschoenen / broek / schoenen / nek / regen / overig |
| `tempMin` | Minimale temperatuur waarbij item wordt aanbevolen |
| `tempMax` | Maximale temperatuur waarbij item wordt aanbevolen |
| `rain` | `yes` = alleen bij regen / `no` = niet bij regen / `any` = altijd |
| `note` | Toelichting zichtbaar in de aanbeveling |

### Aanbevelingslogica (`buildRec()`)
- Filter gear op basis van temperatuur (`tempMin ≤ temp ≤ tempMax`)
- Filter op regen (`rain` vs. antwoord op regenvraag)
- Bij vroege vertrektijd: altijd één extra warme laag suggereren
- Per categorie: meest passende item selecteren
- Altijd-mee items altijd bovenaan tonen

---

## Vragen

Vragen zijn volledig aanpasbaar via Instellingen. Standaard vragen:

| Vraag | Type | Key |
|-------|------|-----|
| Temperatuur | Slider (0–40°C) | `temp` |
| Regen verwacht? | Enkelvoudige keuze | `rain` |
| Type rit | Enkelvoudige keuze | `type` |
| Vertrektijd | Enkelvoudige keuze | `start` |
| Extra bagage? | Meerkeuze | `bags` |

Vraagtypen: `slider`, `single`, `multi`

---

## Categorieën

| ID | Label |
|----|-------|
| `all` | Alles |
| `jas` | Jas |
| `laag` | Tussenlaag |
| `handschoenen` | Handschoenen |
| `broek` | Broek |
| `schoenen` | Schoenen |
| `nek` | Nek |
| `regen` | Regengear |
| `overig` | Overig |

---

## Standaard gear (voorgeladen)

| Item | Categorie | Temp | Regen |
|------|-----------|------|-------|
| Richa Infinity 2 + windvoering | jas | 0–15°C | any |
| Richa Infinity 2 zonder voering | jas | 15–22°C | no |
| Mesh zomerjas | jas | 20–40°C | no |
| Thermoshirt | laag | 0–15°C | any |
| Dunne sporttrui/longsleeve | laag | 10–18°C | any |
| Motorshirt | laag | 15–30°C | any |
| Winterhandschoenen | handschoenen | 0–12°C | any |
| Mid-season handschoenen | handschoenen | 12–22°C | any |
| Zomerhandschoenen | handschoenen | 20–40°C | no |
| Thermobroek | broek | 0–15°C | any |
| Motorjeans | broek | 15–28°C | no |
| Airflow zomerbroek | broek | 18–40°C | no |
| Dainese Suburb Air | schoenen | 15–30°C | any |
| Timberlands | schoenen | 10–30°C | no |
| Normale buff | nek | 0–17°C | any |
| Zomer buff SPF50 | nek | 18–40°C | no |
| Regenpak | regen | 0–40°C | yes |

---

## Opslag

Alle data staat lokaal in localStorage op het device — geen server, geen account nodig.

- Sleutel: `motorapp2`
- Bevat: vragen, gear, altijd-mee items, ritgeschiedenis
- Wissen: via Instellingen → App resetten

---

## Nieuwe Claude Code sessie starten

Bij toekomstige aanpassingen:
1. Start een nieuwe sessie in Claude Code
2. Begin met:
```
Read motor.html carefully.
This is a personal motorcycle gear advisor app.
The README.md explains the full architecture.
Only after reading both files, confirm you understand 
the structure and wait for my instructions.
```
3. Geef daarna je instructie

---

## Bestanden in de repo

| Bestand | Omschrijving |
|---------|-------------|
| `motor.html` | De volledige app — één bestand |
| `README.md` | Dit bestand — architectuur en naslag |

---

## Versie

v1.0 — initiële release
