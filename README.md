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

Zum Testen: Datei im Link öffnen → `Raw`-Ansicht → herunterladen und im Browser öffnen.

## Die Vorlagen

### 🏁 Mathe-Racer (Retrowave)
[`Mathe_Racer_Retrowave.html`](Mathe_Racer_Retrowave.html) – Rennspiel im Retrowave-Look (Pink `#ff4fd8`, Cyan `#35e0ff`, Violett `#B18CD9`): Richtige Antworten geben Tempo, Fehler kosten Zeit, mit Partikeln, Flash und Shake.

**Themen:** `pvs` (Punkt vor Stricht), `units` (Größen & Einheiten), `bruch` (Brüche), `prozent`, `terme` (Terme), `pytta` (Satz des Pythagoras), `zufall` (Wahrscheinlichkeit), `alles` (Mix).

**Anpassen:** Im `<script>`-Block das Objekt `TRACKS` erweitern. Ein Thema ist eine Funktion, die `q(aufgabentext, ergebnis)` zurückgibt:

```js
const TRACKS = {
  // … bestehende Themen …
  meinThema: () => {
    const a = rnd(9) + 2;
    return q(`Ableitung von x^${a} = ?`, a);
  }
};
```

`alles` nimmt neue Themen automatisch in den Mix auf (dort `pick([...])`-Liste ergänzen).

### 🐍 Rechen-Schlange
[`Rechen_Schlange_V2.html`](Rechen_Schlange_V2.html) – Snake im 3B1B-Design mit großem Touch-D-Pad, kompatibel zur Racer-Farbpalette. Richtige Antwort = Futter (wachsen), falsche Antwort = Leben verlieren. Dient außerdem als **Struktur-/Steuerungs-Vorlage** für weitere Apps.

**Themen:** `add1` (bis 20), `add2` (bis 100), `mul` (Einmaleins), `div`, `mix`, `percent` (Prozent & Größen), weitere Generatoren mit kompetitiven Distraktoren.

**Anpassen:** analog über das Objekt `MODES` im `<script>`-Block.

### 🚗 Parkplatz-Puzzle
[`Parkplatz_Puzzle.html`](Parkplatz_Puzzle.html) – Parkplatz-Schiebepuzzle im Rush-Hour-Prinzip für Kinder: Autos und Lkw nur vorwärts/rückwärts schieben, bis das rote Auto die Ausfahrt rechts erreicht. 360 feste, per BFS-Solver generierte und auf Lösbarkeit geprüfte Level in 6 Stufen (1 bis 31 Züge), Sterne pro Level, Zug-zurück, Touch-Steuerung (ziehen oder Pfeiltasten), Fortschritt lokal im Browser. Kein Aufgaben-Generator, eigenes kinderfreundliches Design.

## Abgeleitete Spiele (Oberstufe)

### 🐍 Ableit-Schlange
[`Ableit_Schlange.html`](Ableit_Schlange.html) – Rechen-Schlange-Vorlage, umgerüstet auf das Ableiten mit Potenz- und Faktorregel: Oben steht f(x), auf dem Spielfeld liegen drei Antwort-Pills – die richtige Ableitung und zwei Distraktoren aus typischen Fehlvorstellungen (Exponent bleibt stehen, Faktor n vergessen, konstanter Faktor c vergessen, nur Zähler erniedrigt, Vorzeichen vergessen). Level: Potenzregel (inkl. konstanter Funktionen), Faktorregel (inkl. Bruch-Faktoren wie ½x⁴), negative Exponenten, Bruch-Exponenten (Wurzeln) und Mix. Seit V1.1 mit echter hochgestellter Exponenten-Schrift (HTML-`<sup>` statt Mini-Unicode) und größeren Pills: Bruch-Exponenten wie x⁻¹⁄² sind auch auf dem Handy klar lesbar.

### 🏎️ Mathe-Racer: Ableit-Abfahrt
[`Mathe_Racer_Ableit_Abfahrt.html`](Mathe_Racer_Ableit_Abfahrt.html) – Retrowave-Racer, komplett auf Ableitungen umgerüstet: Es gibt nur noch drei Strecken – `ableit1` (Potenz- & Faktorregel inkl. Konstanten und Bruch-Faktoren), `ableit2` (negative und Bruch-Exponenten) und `mix`. Die Mittelstufen-Strecken sind entfernt. Oben steht f(x) → f′(x) = ?, gelenkt wird in die Spur mit der richtigen Ableitung; auch hier echte hochgestellte Exponenten statt Mini-Unicode.

### 🃏 Ableit-Dobble
[`Ableit_Dobble.html`](Ableit_Dobble.html) – Wettkampf-Dobble für 2–3 Spieler:innen an einem iPad: In der Mitte liegt die Funktion f(x), jede Person hat eine eigene Karte mit sechs Termen (jeweils zur Sitzposition gedreht). Wer als Erste:r die richtige Ableitung f′(x) auf der eigenen Karte antippt, gewinnt die Runde; falsch getippt heißt 1,5 Sekunden gesperrt. Vor dem Start werden die Namen eingegeben, wählbar sind Thema (Potenzregel, Faktorregel, negative und Bruch-Exponenten, Mix) und Rundenzahl (5/10/15). Die Distraktoren stammen aus dem vollen Fehlvorstellungs-Pool des Arbeitsblatts, jede Karte bekommt pro Runde eine eigene Ziehung.

Alle drei Spiele teilen sich denselben Ableitungs-Generator `aufgabe(cN, cD, eN, eD)` für f(x) = (cN/cD)·x^(eN/eD): Er erzeugt die richtige Ableitung c·n·x^(n−1) und einen Pool typischer Schülerfehler, aus dem pro Aufgabe Distraktoren gezogen werden – die Fehlerarten entsprechen der Aufgabe „Finde den Fehler" des begleitenden Arbeitsblatts (Potenz-/Faktorregel).

## Polynom-Spiele (Oberstufe, Summenregel)

Dasselbe Konzept für das termweise Ableiten von Polynomfunktionen (f(x) = axⁿ + … + bx + c, Grad 2 bis 4, mit Fehlvorstellungs-Distraktoren: Absolutglied bleibt stehen, Exponent nicht erniedrigt, Faktor vergessen, Vorzeichen verloren, nur der erste Term abgeleitet). Alle drei Spiele teilen sich den Polynom-Generator `aufgabePoly(grad)`.

### 🐍 Polynom-Schlange
[`Polynom_Schlange.html`](Polynom_Schlange.html) – Ableit-Schlange mit Polynom-Aufgaben: Level Quadratisch/Kubisch/Quartisch/Mix, Pills mit ein- oder zweizeiligen Polynom-Termen und echten hochgestellten Exponenten.

### 🏎️ Mathe-Racer: Polynom-Edition
[`Polynom_Racer.html`](Polynom_Racer.html) – Retrowave-Racer mit vier Polynom-Strecken (Grad 2, 3, 4 und Mix). Vor jedem Tor steht f(x), gelenkt wird in die Spur mit der richtigen Ableitung; die Tore zeichnen Polynome segmentweise mit hochgestellten Exponenten.

### 🃏 Polynom-Dobble
[`Polynom_Dobble.html`](Polynom_Dobble.html) – Wettkampf-Dobble für 2–3 Spieler:innen an einem iPad, identische Mechanik wie das Ableit-Dobble (f(x) in der Mitte, richtige Ableitung auf der eigenen Karte antippen, falsch getippt = kurz gesperrt), mit Polynom-Themen Grad 2 bis 4.

## Neue Spiele aus Vorlagen ableiten

1. Datei kopieren und im `TRACKS`/`MODES`-Objekt die Themen auf das Zielthema umrüsten
2. Titel, Wortmarke und Fragen-Format anpassen; Design-Tokens (CSS-`:root`) unverändert lassen
3. Offline-Test im Browser (Desktop + Handy)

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
