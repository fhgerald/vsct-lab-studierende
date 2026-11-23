# 4 Daten und Simulation

## Was in eurer Gemeinschaft vorbereitet ist

- **Stammdaten aus einem Preset:** Mitglieder, Anlagen, Zählpunkte, Preise. Jede
  Gruppe bekommt ein anderes Preset, damit sich die Gemeinschaften unterscheiden
  (manche haben Überschuss, andere Bedarf).
- **Zwei Jahre 15-Minuten-Werte** bis zum Vortag des Aufbaus. Danach rechnet die
  Simulation jeden Tag den Vortag weiter.
- **Verteilung D+1:** Jeden Tag wird der Vortag eingefroren und die Energie
  innerhalb der Gemeinschaft verteilt, wie es der Netzbetreiber bei einer echten
  Gemeinschaft täte. Meldeschluss je Tag ist 06:00 Wiener Zeit am Folgetag.
- **Ortsverzeichnis Österreich** (nötig für eigene Anlagen).

Die Simulation erzeugt Viertelstundenwerte für Verbrauch (nach den Lastprofilen
H0, G0 und L0) und Erzeugung (nach einer PV-Kurve). **Noch nicht** enthalten:
Wetter, Rauschen, Wärmepumpe, E-Auto. Wetter und Rauschen folgen mit einem
späteren Upgrade (siehe Termine).

## Wo die Daten liegen

| Was | Wo |
|---|---|
| Mitglieder, Anlagen, Zählpunkte | Runtime-Entitäten, Typen `EnergyCommunity/Customer`, `Basic.Energy/OperatingFacility`, `EnergyCommunity/Consumer`, `EnergyCommunity/Producer` |
| Je Zählpunkt und Register ein Anker | `Basic.Energy/EnergyMeasurement` mit `obisCode` |
| 15-Minuten-Werte | Archiv `ec0000000000000000000a01` (`energy-measurements`) |
| Summen je Stunde, Tag, Woche, Monat, Jahr | Rollup-Archive `ec0000000000000000000a02` bis `…a06` |

Für Auswertungen über Monate sind die Rollups der richtige Einstieg. Die Register
(`G.01`, `G.03`, `G.01T`, `P.01T`) erklärt [Seite 3](03-energiegemeinschaft-fachlich.md).

## Einstellungen ändern

Im Studio, Daten-Explorer, Typ `EnergyCommunity/SimulationSettings`. Einstellungen
sind **Revisionen**: Für einen Tag gilt die Revision mit dem jüngsten
`EffectiveFrom`, das nicht nach diesem Tag liegt. Eine Änderung heißt also: **neue
Revision anlegen**, nicht die alte bearbeiten. Rückwirkend geht nicht.

| Feld | Wirkung |
|---|---|
| `EffectiveFrom` | ab wann die Revision gilt |
| `ConsumptionFactor` | Verbrauch skalieren (0,5 bis 2) |
| `PvCapacityFactor` | PV-Leistung skalieren (0 bis 3) |
| `PvSpecificYield` | Ertrag in kWh/kWp und Jahr (Standard 1.050) |
| `Seed` | andere, aber reproduzierbare Streuung |
| `Noise`, `Weather` | Rauschen und Wetter, wirken erst nach dem Upgrade |

Gleiche Einstellungen ergeben bitgleiche Daten.

## Zurücksetzen (Reset)

Wer die Vergangenheit mit neuen Einstellungen sehen will, legt einen
**Reset-Auftrag** an (`EnergyCommunity/SimulationResetRequest`, `Mode` = `Values`
oder `Full`) und gibt der Betreuung Bescheid.

| Modus | Wirkung | Dauer (Richtwert) |
|---|---|---|
| `Values` | Mitglieder bleiben, alle Werte werden neu gerechnet | 90 Tage ≈ 5 min |
| `Full` | Mitglieder und Werte neu, auch mit anderem Preset | 730 Tage ≈ 15 bis 25 min |

`Full` dürft ihr nur bis zum Tag vor Labor 4 beantragen. **Achtung:** Bei `Full`
sind auch Werte weg, die ihr für eigene Zähler gemeldet habt.

## Eigene simulierte Zählpunkte

Wer zusätzliche Anlagen will, deren Werte die Simulation rechnet (zum Beispiel
mehr PV), legt sie in vier Schritten an. Ein in der App angelegter Zählpunkt allein
bekommt **keine** Werte: Die Simulation nimmt nur Zählpunkte mit der Datenquelle
`Simulated`, und die Verteilung D+1 nur solche mit einem Teilnahmezeitraum. Beides
setzt die App nicht, und den Status kann man dort nicht ändern (das geht im echten
Betrieb über die Anmeldung beim Netzbetreiber).

Ein Beispiel liegt in der Gemeinschaft `eg-lehrende`: Erzeuger „Studio-Test PV 20 kWp“,
Nummer `AT0099980000000000000000000000099`.

### 1. Zählpunkt in der App anlegen

App, Gemeinschaft, Zählpunkte, **Neuer Zählpunkt**: Typ (z. B. PV), Anlage, Name,
Nummer (33 Zeichen), Aufteilungsfaktor. Im Studio lässt sich ein Zählpunkt **nicht**
neu anlegen, weil das Formular dort die Pflicht-Verknüpfung zur Anlage nicht kennt
(Fehler „Inbound association … has minimum multiplicity of 'One'“).

### 2. Im Studio Datenquelle, Leistung und Status setzen

Studio, Daten-Explorer, Typ `EnergyCommunity/Producer` (bei Verbrauchern
`EnergyCommunity/Consumer`), Zählpunkt suchen, öffnen, **Edit**:

| Feld | Wert |
|---|---|
| `Metering data source` | `Simulated` |
| `Energy production capacity` | Leistung in kWp, z. B. 20 (leer: der Simulator nimmt 10) |
| `State` | `Active` |

Bei Verbrauchern statt der Leistung den Jahresverbrauch (`Energy consumption`, kWh)
und das Lastprofil (`Load profile`, H0/G0/L0). **Save.** Unter dem Namen steht die
**rtId** des Zählpunkts (24 Zeichen, mit Kopier-Knopf); ihr braucht sie im nächsten
Schritt.

### 3. Teilnahmezeitraum im GraphQL-Playground anlegen

Auch den Teilnahmezeitraum kann das Studio-Formular nicht anlegen (gleicher Grund:
Pflicht-Verknüpfung zum Zählpunkt). Deshalb im Playground
`https://assets.machasing.com/tenants/<tenant>/graphql/playground`, `<RTID>` zweimal
ersetzen:

```graphql
mutation {
  runtime {
    energyCommunityParticipationPeriods {
      create(entities: [{
        rtWellKnownName: "<RTID>_participation"
        timeRange: { from: "2026-11-21T23:00:00Z", to: "2099-12-31T23:59:59Z" }
        meteringPoint: [{ target: { rtId: "<RTID>", ckTypeId: "EnergyCommunity/Producer" }, modOption: CREATE }]
      }]) { rtId rtWellKnownName timeRange { from to } }
    }
  }
}
```

- `from` ist der erste Tag der Teilnahme, **Mitternacht Wiener Zeit in UTC**
  (`23:00Z` des Vortags im Winter, `22:00Z` im Sommer). Das Beispiel heißt: ab 22.11.2026.
- Bei Verbrauchern `ckTypeId: "EnergyCommunity/Consumer"`.
- Pro Zählpunkt **ein** Zeitraum. Ein zweiter Aufruf mit derselben rtId schlägt fehl,
  weil der `rtWellKnownName` schon vergeben ist.
- Antwort prüfen: Ein Fehler kommt mit HTTP 200 im Feld `errors`.

### 4. Warten und prüfen

Die Simulation läuft täglich um 04:30 UTC und rechnet den Vortag. Beim ersten Lauf legt
sie die Messanker des neuen Zählpunkts selbst an. Werte gibt es also ab dem Tag,
an dem ihr fertig wart, sichtbar am Morgen danach. Die Verteilung dieses Tages folgt
am Abend des nächsten Tages (20:00 UTC) und zählt den Zählpunkt erst ab `from`.

Prüfen im Playground (zeigt Datenquelle, Status, Zeitraum und die Zahl der Anker; nach
dem ersten Lauf sollte bei einem Erzeuger mindestens ein Anker da sein):

```graphql
{ runtime { energyCommunityProducer(first: 100) { items {
  rtId meteringPointNumber meteringDataSource state energyProductionCapacity
  periods(ckTypeIds: ["EnergyCommunity/ParticipationPeriod"]) { totalCount }
  children(ckTypeIds: ["Basic.Energy/EnergyMeasurement"]) { totalCount }
} } } }
```

Werte für Tage **vor** dem Anlegen gibt es nur mit einem Reset `Values` (siehe oben).

**Achtung beim Reset `Full`:** Er löscht alle Zählpunkte mit der Datenquelle `Simulated`,
also auch eure eigenen, samt Teilnahmezeitraum, Messankern und der Anlage, wenn sie
nur simulierte Zählpunkte hat. Danach müsst ihr sie neu anlegen.

Zum Unterschied zu [Seite 5](05-eigene-zaehler.md): Dort meldet ihr die Werte selbst
(`SelfReported`, ab Labor 4b); hier rechnet sie die Simulation.

## Presets

Richtwerte je Kalenderjahr; im Sommer und Winter unterscheiden sie sich deutlich.

| Preset | Zusammensetzung | Deckungsgrad D | Überschussquote U | am Markt |
|---|---|---|---|---|
| `legacy` | 14 große Verbraucher, 3 PV | 14–19 % | ≤ 1 % | Käufer |
| `pv-dorf` | 30 Haushalte, 2 Betriebe, 12 × PV 15 kWp | 40–55 % | 55–68 % | mittags Verkäufer, abends Käufer |
| `gewerbepark` | 8 Betriebe, 4 Haushalte, 4 × PV 100 kWp | 55–75 % | 12–35 % | eher Käufer |
| `landwirtschaft` | 10 Höfe, 15 Haushalte, 6 × PV 30 kWp | 30–42 % | 58–70 % | mittags Verkäufer |
| `stadtblock` | 60 Haushalte, 1 × PV 20 kWp | 10–18 % | ≤ 3,5 % | reiner Käufer |
| `wasserkraft-tal` | 25 Haushalte, 2 Betriebe, Kleinwasserkraft + PV | 65–82 % | 25–40 % | Nachtverkäufer (Werte nach dem Upgrade) |

## Abfragen: worauf ihr achten müsst

- **Zeitzonen.** Archive speichern UTC. Ein Tag der Gemeinschaft beginnt um
  Mitternacht Wiener Zeit (`22:00Z` im Sommer, `23:00Z` im Winter).
- **15-Minuten-Raster.** Abfragen und Meldungen immer auf `:00`, `:15`, `:30`,
  `:45` legen.
- **Attribute immer explizit anfordern.** Wer bei generischen GraphQL-Abfragen
  (`runtimeEntities`) `attributeNames` weglässt, bekommt alle Attribute.
- **GraphQL-Fehler kommen mit HTTP 200.** Immer das Feld `errors` in der Antwort
  prüfen.
- **Rundung.** Die Verteilung rundet je Viertelstunde auf 0,001 kWh **ab**.
  `G.01T` liegt deshalb leicht unter `G.01`. Das ist so gewollt und keine Lücke.
- **Seitenweises Lesen von Stream-Daten.** Seit OctoMesh 3.5.77 (im Labor seit
  17.11.) haben die Seiten eine feste Reihenfolge: nach Zeit, dann nach `rtId`.
  `sortOrder` ist optional. Vorher war die Reihenfolge ohne `sortOrder` nicht
  festgelegt; das war ein Fehler der Plattform.

Wer was macht (Plattform oder ihr), steht auf der Teamseite
[Energiegemeinschaft](08-team-energiegemeinschaft.md) unter „Zuständigkeiten“.

Weiterführend: Tutorial
[Accessing data](https://docs.meshmakers.cloud/docs/tutorials/accessingData).
