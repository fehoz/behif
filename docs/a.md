# huvet

huvet ist ein TypeScript-Werkzeug, das YAML-Dokumente auf Probleme bei doc summary untersucht und einen genauen Exit-Code zurückgibt.

huvet - doc summary für YAML-Dokumente, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) und [Wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Kurz gesagt: YAML 1.1 und 1.2 sind sich bei Oktal-Literalen und der Schreibweise boolescher Werte uneinig. Außerdem sind Merge-Schlüssel (<<) eine Erweiterung aus 1.1, die manche 1.2-Parser verwerfen.

## Installation

```sh
npm install github:fehoz/behif
```

Eine einzelne Datei, nur die Standardbibliothek. Läuft mit Node 20 oder neuer.

## Ausführen

```sh
npx huvet sample.yaml
```

Aus dem Code heraus:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit-Codes: 0 sauber, 1 Befunde, 2 Eingabe nicht lesbar.

## Schalter

| Option | Wirkung |
|---|---|
| `-` | von stdin lesen |
| `--limit N` | höchstens N Dokumente prüfen |
| `--silent` | Ausgabe unterdrücken; nur der Exit-Code zählt |
| `--write` | eine reparierte Kopie als <input>.fixed speichern |

## Was erkannt wird

- Das Norwegen-Problem: NO, off und y ohne Anführungszeichen werden unter YAML 1.1 zu booleschen Werten.
- Ein Dokument kann mehrere Streams enthalten, die durch --- getrennt sind.
- Anker und Aliase können exponentiell anwachsen (das Muster „billion laughs“).

## Fragen

**Funktioniert es in Pipelines?**
Das ist der Haupteinsatzzweck. Prüfen Sie den Exit-Code oder parsen Sie das ndjson.

**Wie groß dürfen Eingaben sein?**
Eingaben werden Dokument für Dokument verarbeitet, die Größe ist also durch die Festplatte begrenzt und nicht durch den Arbeitsspeicher.

**Werden meine YAML-Dokumente verändert?**
Nein. `--write` legt eine separate Datei an und lässt das Original unangetastet.


## Bekannte Lücken

Geschwindigkeit ist zweitrangig gegenüber korrekten, wiederholbaren Ergebnissen.

## Mithelfen

Wenn etwas falsch gemeldet wird, hängen Sie die Eingabe an; mehr brauche ich nicht.

## Hinweise zu YAML-Dokumenten

YAML 1.1 und 1.2 sind sich bei Oktal-Literalen und der Schreibweise boolescher Werte uneinig. Merge-Schlüssel (<<) sind eine Erweiterung aus 1.1, die manche 1.2-Parser verwerfen. Das Norwegen-Problem: NO, off und y ohne Anführungszeichen werden unter YAML 1.1 zu booleschen Werten. Ein Dokument kann mehrere Streams enthalten, die durch --- getrennt sind. Anker und Aliase können exponentiell anwachsen (das Muster „billion laughs“). Zur Einrückung sind keine Tabulatoren erlaubt, nur Leerzeichen.

## Beispielausgabe

```
huvet [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
huvet [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
huvet [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
huvet [pass] document #4: a document can hold several streams separated by ---
huvet [pass] document #5: anchors and aliases can expand exponentially (the billion la
huvet [repair] document #6: tabs are not allowed for indentation, only spaces
huvet [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
huvet [repair] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
huvet [note] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Jede Regel hat eine Fixture unter tests/ und einen erwarteten Bericht; der Runner vergleicht beide exakt. Ein behobener Fehler bekommt eine neue Fixture.

## Getroffene Entscheidungen

Die Ausgabe ist geordnet und reproduzierbar. Standardmäßig streng, mit Schaltern zum Lockern. Mehrdeutigkeiten werden gemeldet und niemals geraten.

## Verlauf

- v0.1.0: erste getaggte Veröffentlichung.
