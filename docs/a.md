# wumos

wumos ist ein Python-Werkzeug, das Farbwerte auf Probleme bei css map untersucht und einen genauen Exit-Code zurückgibt.

wumos - css map für Farbwerte, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) und [Wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Man nimmt leicht an, das sei längst gelöst. Ist es aber nicht: Benannte CSS-Farben weichen leicht von gleich geschriebenen X11-Namen ab, und SRGB-Werte sind gammakodiert, sodass das Ergebnis beim Mitteln dunkler wird.

## Installation

```sh
pip install git+https://github.com/fehoz/behif
```

Eine einzelne Datei, nur die Standardbibliothek. Läuft mit Python 3.10 oder neuer.

## Ausführen

```sh
python -m wumos sample.color
```

Aus dem Code heraus:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit-Codes: 0 sauber, 1 Befunde, 2 Eingabe nicht lesbar.

## Schalter

| Option | Wirkung |
|---|---|
| `--format ndjson` | ein JSON-Objekt pro Befund |
| `--write` | eine reparierte Kopie als <input>.fixed speichern |
| `-` | von stdin lesen |

## Was erkannt wird

- Hex-Farben gibt es in Formen mit 3, 4, 6 und 8 Stellen.
- Die Helligkeit in HSL ist wahrnehmungsmäßig nicht gleichabständig; OKLCH kommt dem näher.
- Der WCAG-Kontrast verwendet die relative Leuchtdichte und nicht die wahrgenommene Helligkeit.

## Fragen

**Warum nur eine Datei?**
Damit man sie in ein Repository übernehmen und in wenigen Minuten prüfen kann.

**Ist die Reihenfolge deterministisch?**
Befunde werden nach Position und dann nach Regelname sortiert.

**Funktioniert es in Pipelines?**
Das ist der Haupteinsatzzweck. Prüfen Sie den Exit-Code oder parsen Sie das ndjson.


## Bekannte Lücken

Fehlerhafte Farben werden markiert, aber nicht repariert.

## Mithelfen

Wenn etwas falsch gemeldet wird, hängen Sie die Eingabe an; mehr brauche ich nicht.

## Hinweise zu Farbwerten

Benannte CSS-Farben weichen leicht von gleich geschriebenen X11-Namen ab. SRGB-Werte sind gammakodiert, deshalb wird das Ergebnis beim Mitteln dunkler. Hex-Farben gibt es in Formen mit 3, 4, 6 und 8 Stellen. Die Helligkeit in HSL ist wahrnehmungsmäßig nicht gleichabständig; OKLCH kommt dem näher. Der WCAG-Kontrast verwendet die relative Leuchtdichte und nicht die wahrgenommene Helligkeit. Alpha kann als 0-1 oder als Prozentwert geschrieben werden.

## Beispielausgabe

```
wumos [note] color #1: named CSS colors differ slightly from X11 names with the sam
wumos [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
wumos [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
wumos [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
wumos [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Jede Regel hat eine Fixture unter tests/ und einen erwarteten Bericht; der Runner vergleicht beide exakt. Ein behobener Fehler bekommt eine neue Fixture.

## Getroffene Entscheidungen

Befunde gehen nach stdout, Diagnosen nach stderr. Die Ausgabe ist geordnet und reproduzierbar. Nur Schalter, keine Konfigurationsdatei.

## Verlauf

- v0.1.0: erste getaggte Veröffentlichung.

## Umfang

wumos kümmert sich ausschließlich um css map für Farbwerte. Alles darüber hinaus, etwa Formate umzuwandeln oder andere Probleme zu beheben, bleibt anderen Werkzeugen überlassen, damit die Ausgabe klein und vorhersehbar bleibt.

## Status

Das Projekt ist jung, wird aber täglich genutzt. Jede Version steht mit Hinweisen auf der Release-Seite, und die Changelog-Datei spiegelt diese Hinweise wider.
