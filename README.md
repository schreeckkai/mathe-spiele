# Mathe-Spiele 🎮

Sammlung von **Vorlagen für HTML5-Mathe-Spiele**: Jede Datei ist ein komplettes, offline lauffähiges Spiel und zugleich eine Schablone für beliebige Mathe-Themen. Die Aufgaben sind nicht fest eincodiert, sondern werden von **Aufgaben-Generatoren** erzeugt, mit Distraktoren, die typische Schülerfehler abdecken. Ein neues Thema ist meist nur ein neuer Generator-Eintrag.

Zielgruppe: Schüler:innen (Klasse 5–10 und gymnasiale Oberstufe) und Patenkinder. Einsatz im Unterricht, auf dem Handy, offline im Browser.

## 🎯 Direktlinks zu den Spielen

| Spiel | Version | Direktlink |
|---|---|---|
| Mathe-Racer (Retrowave) | Retrowave, Stand 15.11.2026 | [Mathe_Racer_Retrowave.html](Mathe_Racer_Retrowave.html) |
| Rechen-Schlange | V2, Stand 15.11.2026 | [Rechen_Schlange_V2.html](Rechen_Schlange_V2.html) |
| Parkplatz-Puzzle | 360 Level, Stand 05.12.2026 | [Parkplatz_Puzzle.html](Parkplatz_Puzzle.html) |
| Ableit-Schlange | V1.1, Stand 08.12.2026 | [Ableit_Schlange.html](Ableit_Schlange.html) |
| Mathe-Racer: Ableit-Abfahrt | V1.1, Stand 08.12.2026 | [Mathe_Racer_Ableit_Abfahrt.html](Mathe_Racer_Ableit_Abfahrt.html) |
| Ableit-Dobble | V1, Stand 08.12.2026 | [Ableit_Dobble.html](Ableit_Dobble.html) |
| Polynom-Schlange | V1, Stand 16.12.2026 | [Polynom_Schlange.html](Polynom_Schlange.html) |
| Mathe-Racer: Polynom-Edition | V1, Stand 16.12.2026 | [Polynom_Racer.html](Polynom_Racer.html) |
| Polynom-Dobble | V1, Stand 16.12.2026 | [Polynom_Dobble.html](Polynom_Dobble.html) |
| Graphen-Raten | V1, Stand 11.12.2026 | [Graphen_Raten_V1.html](Graphen_Raten_V1.html) |
| Graphen-Raten V2 | V2, Stand 10.12.2026 | [Graphen_Raten_V2.html](Graphen_Raten_V2.html) |
| Graphen-Bauen (Fokus-App) | V1, Stand 10.12.2026 | [Graphen_Bauen_V1.html](Graphen_Bauen_V1.html) |
| Graphen-Raten V3 | V3, Stand 11.12.2026 | [Graphen_Raten_V3.html](Graphen_Raten_V3.html) |
| Graphen-Bauen V2 (Schnipsel) | V2, Stand 11.12.2026 | [Graphen_Bauen_V2.html](Graphen_Bauen_V2.html) |

Zum Testen: Datei im Link öffnen → `Raw`-Ansicht → herunterladen und im Browser öffnen.

## Die Vorlagen

### 🏁 Mathe-Racer (Retrowave)
[`Mathe_Racer_Retrowave.html`](Mathe_Racer_Retrowave.html) – Rennspiel im Retrowave-Look (Pink `#ff4fd8`, Cyan `#35e0ff`, Violett `#B18CD9`): Richtige Antworten geben Tempo, Fehler kosten Zeit, mit Partikeln, Flash und Shake.

**Themen:** `pvs` (Punkt vor Stricht), `units` (Größen & Einheiten), `bruch` (Brüche), `prozent`, `terme` (Terme), `pytta` (Satz des Pythagoras), `zufall` (Wahrscheinlichkeit), `alles` (Mix).

**Anpassen:** Im `<script>`-Block das Objekt `TRACKS` erweitern. Ein Thema ist eine Funktion, die `q(aufgabentext, ergebnis)` zurückgibt.

### 🐍 Rechen-Schlange
[`Rechen_Schlange_V2.html`](Rechen_Schlange_V2.html) – Snake im 3B1B-Design mit großem Touch-D-Pad, kompatibel zur Racer-Farbpalette. Richtige Antwort = Futter (wachsen), falsche Antwort = Leben verlieren. Dient außerdem als **Struktur-/Steuerungs-Vorlage** für weitere Apps.

### 🚗 Parkplatz-Puzzle
[`Parkplatz_Puzzle.html`](Parkplatz_Puzzle.html) – Parkplatz-Schiebepuzzle im Rush-Hour-Prinzip.

## Abgeleitete Spiele (Oberstufe)

### 🐍 Ableit-Schlange
[`Ableit_Schlange.html`](Ableit_Schlange.html) – Rechen-Schlange-Vorlage, umgerüstet auf das Ableiten mit Potenz- und Faktorregel.

### 🏎️ Mathe-Racer: Ableit-Abfahrt
[`Mathe_Racer_Ableit_Abfahrt.html`](Mathe_Racer_Ableit_Abfahrt.html) – Retrowave-Racer, komplett auf Ableitungen umgerüstet.

### 🃏 Ableit-Dobble
[`Ableit_Dobble.html`](Ableit_Dobble.html) – Wettkampf-Dobble für 2–3 Spieler:innen an einem iPad.

## Polynom-Spiele (Oberstufe, Summenregel)

Dasselbe Konzept für das termweise Ableiten von Polynomfunktionen (f(x) = axⁿ + … + bx + c, Grad 2 bis 6, maximal 3 Summanden) mit Fehlvorstellungs-Distraktoren: Absolutglied bleibt stehen, Exponent nicht erniedrigt, Faktor vergessen, Vorzeichen verloren, nur der erste Term abgeleitet. Alle drei Spiele teilen sich den Polynom-Generator `aufgabePoly()`.

### 🐍 Polynom-Schlange
[`Polynom_Schlange.html`](Polynom_Schlange.html) – Ableit-Schlange mit Polynom-Aufgaben: Aufgaben kommen gemischt (keine Level-Auswahl), Pills mit ein- oder zweizeiligen Polynom-Termen und echten hochgestellten Exponenten.

### 🏎️ Mathe-Racer: Polynom-Edition
[`Polynom_Racer.html`](Polynom_Racer.html) – Retrowave-Racer mit gemischten Polynomen (Grad 2 bis 6, max. 3 Summanden, keine Strecken-Auswahl). Vor jedem Tor steht f(x), gelenkt wird in die Spur mit der richtigen Ableitung; die Tore zeichnen Polynome segmentweise mit hochgestellten Exponenten.

### 🃏 Polynom-Dobble
[`Polynom_Dobble.html`](Polynom_Dobble.html) – Wettkampf-Dobble für 2–3 Spieler:innen an einem iPad, identische Mechanik wie das Ableit-Dobble (f(x) in der Mitte, richtige Ableitung auf der eigenen Karte antippen, falsch getippt = kurz gesperrt), mit gemischten Polynomen (Grad 2 bis 6, max. 3 Summanden).

### 🕵️ Graphen-Raten
[`Graphen_Raten_V1.html`](Graphen_Raten_V1.html) – Hinweis-Eliminationsspiel für 1–3 Spieler:innen (Hotseat am iPad, abwechselnd pro Runde). **Modus „Raten":** 12 Funktionsgraphen liegen als Snippets vor, einer ist heimlich das Ziel; per Button werden Schritt für Schritt Fachbegriff-Hinweise aufgedeckt (Nullstellen, Extremstellen, Wendepunkt, Polstelle, Periode, Amplitude, Symmetrie), falsche Graphen werden angetippt und abgewählt. Punkte = wenige Hinweise = mehr Punkte. **Modus „Bauen":** Ziel-Graph wird verbal beschrieben, die Spielenden tippen den passenden Funktionsterm, Live-Vorschau plottet, Prüfung numerisch an 41 Stellen. **KCGO-Bezug:** E.1 (ganzrationale Funktionen, Betrag, besondere Punkte), E.4 (e-Funktion), E.5 (sin/cos: Periode, Amplitude), Q1.3 (Kurvendiskussion: Nullstellen/Extrema/Wendepunkt), Q2.1 (gebrochenrational: Polstelle). **Anpassen:** Array `FUNCS` oben im `<script>`-Block – jeder Eintrag braucht `term`, `f(x)` und 5 gestufte `hints`.

### 🕵️ Graphen-Raten V2
[`Graphen_Raten_V2.html`](Graphen_Raten_V2.html) – V1 mit härterer Darstellung: Die Graphen **verlassen das sichtbare Koordinatensystem** (Rahmen mit Achsen) und verlaufen außerhalb **parallel zu einer der Achsen** (Asymptoten, steile Äste); gezeigt wird ein Ausschnitt (Fenster ±3, Achsen in den Kacheln beschriftet). **20 Funktionen** mit Oberstufe-Fachsprache in Hinweisen und Bau-Beschreibungen (Verschiebung/Streckung in x-/y-Richtung, Definitionsbereich, waagerechte/senkrechte Asymptote, Globalverlauf, Frequenz, Knickstelle …): Parabeln (verschoben, gestreckt, faktorisierte Nullstellen), Polynome 3. Grades, e^x / e^(-x) / e^(0,5x), ln(x), sin/cos (Amplitude, Frequenz, Phasenverschiebung), Betragsfunktionen, 1/x und 1/(x-1), √x. **Modus „Bauen":** Ziel wird verbal beschrieben (Feld `desc`), Term-Eingabe mit Live-Vorschau im Koordinatensystem, numerische Prüfung an 81 Stellen (Definitionsbereich des Ziels wird korrekt ausgespart). **KCGO-Bezug:** wie V1 (E.1, E.4, E.5, Q1.3, Q2.1); ln(x) und √x erst ab Q1/Q2.1. **Anpassen:** Array `FUNCS` – Felder `term`, `f(x)`, `desc`, 5 `hints`.

### 🔧 Graphen-Bauen (Fokus-App)
[`Graphen_Bauen_V1.html`](Graphen_Bauen_V1.html) – eigene Bau-App mit **Funktionstyp-Fokus**: Ziel-Graph wird groß mit **beschrifteten Achsen** geplottet und in Fachsprache beschrieben; der eingegebene Term wird live in einem zweiten Diagramm darunter geplottet; Prüfung numerisch an 81 Stellen (Definitionsbereich des Ziels wird ausgespart). Fokus wählbar (Polynome / Trigonometrisch / e-Funktionen & ln / Betrag-gebrochen-Wurzel / Gemischt): ca. 85 % der Ziele aus dem Fokus-Typ, der Rest als Distraktoren. Punkte = max(1, 6 − Fehlversuche). **Anpassen:** Array `FUNCS` mit Feldern `term`, `f(x)`, `typ`, `typName`, `desc`.

### 🕵️ Graphen-Raten V3

Pro Runde nur **6 Graphen** (1 heimliches Ziel + 5 Distraktoren) im 3er-Raster, größere Kacheln für bessere Lesbarkeit. Die Distraktoren kommen aus der Map `CONFUSE`, also **typische Fehlvorstellungen** zum Ziel (z. B. `sin(2*x)` vs. `2*sin(x)`, `(x-2)^2` vs. `x^2-4`, `exp(-x)` vs. `exp(x)`, `|x|` vs. `x`) – Schwierigkeit läuft über die Distraktoren, nicht über die Anzahl. Achsen beschriftet, Graphen verlassen das Koordinatensystem (Ausschnitt ±3). Punkte = max(1, 6 − Hinweise). KCGO: E.1, E.4, E.5, Q1.3, Q2.1 (1/x erst Q2.1). Anpassung: `FUNCS` (term/f/hints) und `CONFUSE` (term → Distraktor-Terme).

### 🧩 Graphen-Bauen V2 (Schnipsel)

Zwei Modi: **🧩 Schnipsel legen** (Default) – Zielgraph verbal beschrieben, in **4 vertikale Streifen** geschnitten und gemischt im Pool, plus **1 Distraktor-Schnipsel** aus `CONFUSE`; per Tippen in die 4 Slots legen (Orientierung: Achsenbeschriftung + stetige Stoßstellen). **🔤 Term tippen** wie V1: Term eingeben, numerischer Check an 81 Stellen. Topic-Fokus (Polynome / trigonometrisch / e-Funktion & ln / andere) mit 85%-Regel, Fenster x ∈ [-6; 6], y ∈ [-4; 4]. Punkte = max(1, 6 − Fehlversuche). Anpassung: `FUNCS` (term/typ/typName/desc/f), `CONFUSE`, `N` (Anzahl Streifen).

## Neue Spiele aus Vorlagen ableiten

1. Datei kopieren und im `TRACKS`/`MODES`-Objekt die Themen auf
 das Zielthema umrüsten2. Titel, Wortmarke und Fragen-Format anpassen; Design-Tokens (CSS-`:root`) unverändert lassen3. Offline-Test im Browser (Desktop + Handy)

## Design-Konventionen (verbindlich für alle Spiele)

- Hintergrund `#0a0c10`, Flächen `#0e1218` / `#12161d`, Text linksbündig, keine Glows außer Spielfeld
- Retrowave-Akzente: Pink `#ff4fd8`, Cyan `#35e0ff`, Violett `#B18CD9`; Basis-Variablen aus `Rechen_Schlange_V2.html`
- Dezente Creepster-Wortmarke in Braun `#644533`, Akzent Teal `#5CD0B3`
- Touch-optimiert (D-Pad bzw. große Buttons)
- Keine externen Loader/CDNs (Offline-Fähigkeit)

## Verwandte Projekte

- [Lernkarten](https://github.com/schreeckkai/Lernkarten) – JSON-Kartenstapel und Lernkarten-Trainer (GitHub Pages)
- [Mathe_Apps](https://github.com/schreeckkai/Mathe_Apps) – kleine Apps für den Unterricht
- [komplexe-geogebra-apps](https://github.com/schreeckkai/komplexe-geogebra-apps) – interaktive GeoGebra-Lernapps
